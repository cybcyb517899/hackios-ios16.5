# HakiOS on Xiaomi 13 Ultra (ishtar) — 进度交接（2026-11-18 02:00）

## 当前状态：UI 约 95%

显示链路已从内核一路打通到 CoreAnimation 窗口服务；剩下 SpringBoard 启动前置服务未满足。

## 已验证可用（不要重复踩坑）

| 项 | 结论 |
|---|---|
| 引导链 | `fastboot boot work/fd/hakios-u-boot-ishtar.img` → `oem ramdisk` / `stage root.apfs` / `stage payload` / `oem run` |
| 角色 | md0 = resident（`oem ramdisk` 的 HakiOS root.apfs）；payload 的 `ramdisk=` 是 md1，挂 `/redwood`（用 4MB dummy） |
| 系统盘 | `ramdump` = `/dev/block/sda30`，iOS System 写偏移 1MB，`ufsroot=ramdump:0x100000:0x93a00000` |
| 显示服务 | 类名必须是 **`AppleM2CLCD`**（backboardd 只匹配 AppleH1CLCD / AppleM2CLCD） |
| `device_type` | 必须是 **OSData**（`<"display">`），字符串会导致 `NSString getBytes:range:` 异常 |
| 框架调用 | `IOMobileFramebufferGetMainDisplay` 需要**输出参数指针** `io_connect_t *`（传 NULL 返回 0xe00002c2） |
| 窗口服务 | backboardd 内部函数 `BKDisplayStartWindowServer` @ file off `0x10001d7f0`（注意本机 slide 后变 0x100…7f0） |
| 触发顺序 | **先** GetMainDisplay 填充显示列表，**再** 调 StartWindowServer（否则 headless/卡住） |
| 必要补丁 | 给 NSString 动态加 `getBytes:range:` 方法（runtime class_addMethod），否则 CA 建显示列表时 abort |
| 结果 | `StartWindowServer: main display info: CAWindowServerDisplay 1125x2436 scale:3 nativeRotation:0` |

关键产物：
- 内核：`work/refs2/hakios-xnu-kernel/hakios-kernel-devt`
- payload：`work/fd/payload-devt.bin`（cmdline 含 `ishtariolog=backboardd`）
- root：`work/refs2/hakios-kernel/userland/root.apfs`（含 `libishtarlog.dylib`，注入 SpringBoard/backboardd）

## 注入库 libishtarlog.dylib 现在做的事

1. 信号处理 + 心跳 + 线程 PC 采样（日志走 `kern.ishtar_log` sysctl → 内核日志）；
2. 延迟 2 秒：`GetMainDisplay` → `StartWindowServer`；
3. `NSSetUncaughtExceptionHandler` + 崩溃栈回溯（定位到 CA 建显示列表异常）；
4. runtime 给 NSString 补 `getBytes:range:`。

## 卡点

**（2026-11-18 更新：GPU 已确认为关键）**

- CA 启动窗口服务时会轮询 **`IOAcceleratorES`（GPU 加速服务）300 次 ×100ms = 30 秒**，无 GPU 时白等；已在驱动中加 **`IOAcceleratorES` 桩服务**（`MiniIOMobileFramebuffer.cpp` 的 `IOAcceleratorES` / `MiniIOAcceleratorStart`），backboardd 立即 `matching -> 1 found`，30 秒等待消失；
- 窗口服务随即 0.2 秒完成：`CAWindowServerDisplay 1125×2436 scale:3`；
- 但 SpringBoard 主线程仍然卡在 `_BKSDisplayGetMainScreenInfo ← BKSDisplayServicesStart` 等 backboardd 的 XPC 回复；
- 已验证 **dyld interpose（__DATA,__interpose）在本环境不生效**（getpid 测试 0 次触发）；
- 已验证 `dlsym(RTLD_DEFAULT, "BKSDisplayServicesStart")` 因 flat namespace 返回 **SpringBoard 自身 stub**；从镜像列表取 BackBoardServices 基址 + `0xd374` 偏移可得真实实现地址（例如 0x1cb567374）；
- 在 SpringBoard 可写段扫描该地址 **0 个槽**（说明导入走 auth stub / 或段未覆盖），stub 解码器也暂未匹配（`stubpatch 0`）；
- **SpringBoard 是 112KB 启动壳**（整文件仅 1 个导入 `_SBSystemAppMain`），UI 在 SpringBoardUI 等框架里；
- **关键坑一**：SpringBoard 里 BackBoardServices 有**两份映射**——dyld 镜像列表里的基址（如 `0x233902000`）与真正执行代码的基址（如 `0x1be87e000`）不同，按镜像列表打补丁无效；
- **关键坑二**：线程在我们打补丁**之前**就已进入 `__BKSDisplayGetMainScreenInfo` 的 `mach_msg` 等待，改函数入口无法唤醒已阻塞的调用；
- 共享缓存代码改写需 `VM_PROT_COPY`，且偶发 `mprotect` 失败（同一镜像有时成功有时失败）；
- 全局 GOT 扫描（所有镜像、所有可写段、匹配两份 BKS 基址的两个函数地址）结果 `patched 0`——调用方槽里存的不是朴素函数地址（auth/chained 指针）。

**2026-11-19 凌晨新增（真机验证）**

- **Entitlement 不是原因**：内核加了 `kern.ishtar_ent` 探针，实测 SpringBoard 有 `com.apple.backboard.client`（返回 0），说明签名里的 entitlements 正常传递；
- **在 backboardd 里调客户端 API `BKSDisplayServicesStart`（BKS+0xd374）会崩**（`crash pc` 在 BKS 内）——不要在 backboardd 进程内调用；
- **找到显示服务的真正注册点**：backboardd `file offset 0xa360` 的函数 → 调 `_GSRegisterPurpleNamedPort("com.apple.backboard.display.services")`（GraphicsServices 的 purple 端口注册），并用 `BKDisplayServices MiG Server` 作名字；裸调用它（无参数）会崩，说明需要 GraphicsServices 已初始化或正确的参数/线程；
- 结论：**backboardd 的显示服务 MIG 监听是通过 `GSRegisterPurpleNamedPort` 注册的**；若该注册失败（我们的 launchd/GraphicsServices 环境不完整），SpringBoard 的请求就永远没人处理——与观察完全一致；
- 同时确认：`+[CAWindowServer server]` 能半启动 CA（有 CAWindowServerDisplay），`setDisablesUpdates:NO` 也能调用，但没有客户端提交 → 无 surface/swap；
- 已修复 `MiniIOSurface::returnSurface` 对已映射 surface 返回 `base=~0` 的 bug（对应 ios-sweet 0068），内核 `payload-surf.bin` / `payload-ent.bin` 已构建；
- 稳定配置恢复：`root.apfs`（不含崩溃调用）+ `payload-ent.bin`。

**下一步**：
1. 在 backboardd 里直接调 `GSRegisterPurpleNamedPort`（dlsym GraphicsServices）并记录返回值，确认是否注册失败；
2. 若失败，查 GraphicsServices 初始化要求（`_GSInitialize` / bootstrapped purple port：launchd 需要 `com.apple.graphics-services` 或 `SpringBoard` 先建 purple 端口）；
3. 若成功，再调 0xa360 那个注册函数（在其之前 GS 已初始化）。

**（旧）下一步**：
1. 从 **backboardd 侧**解决根因：让它回复 SpringBoard 的显示服务 XPC（先搞清它卡在哪个 handler；可用内核 Mach 消息统计或给 backboardd 注入 XPC 层日志——interpose 不生效，需换 GOT 补丁或对 backboardd 用 `xpc_connection_create_mach_service` 的 dlsym hook）；
2. 或者绕开 SpringBoard：直接在 backboardd 里驱动 CA 渲染一个测试画面（验证软件渲染链路），再考虑 UI 宿主；
3. 保留的稳定配置：`payload-vsync.bin` + 静默版 `root.apfs`（GPU 桩、vsync 通用化、不再做危险的代码改写）。

## 离线准备（2026-11-18 晚，手机在安卓）

已把 **bootstrap / XPC 追踪**编进 `libishtarlog.dylib` 并打进 `userland/root.apfs`（已校验镜像内 `/lib/libishtarlog.dylib` 含 `bootstrap miss` / `xpc service` 字符串）：

- interpose `bootstrap_look_up` / `bootstrap_look_up2`：失败时打印 `bootstrap miss: <服务名> <错误码>`；
- interpose `xpc_connection_create_mach_service`：打印前 120 条 `xpc service: <名字>`；
- 链接参数 `-Wl,-undefined,dynamic_lookup`；`__DATA,__interpose` 段已确认存在（0x30 = 3 项）。

明天插上手机后直接：

1. `fastboot boot work/fd/hakios-u-boot-ishtar.img`；
2. `oem ramdisk` + `stage work/refs2/hackios-kernel/userland/root.apfs` + `stage work/fd/payload-devt.bin` + `oem run`；
3. 跑 60 秒后取内核日志，grep `bootstrap miss` / `xpc service`；
4. 若 `bootstrap miss` 为空但有 XPC 名字，说明服务存在但连接不成功，再 hook `xpc_connection_resume` 与回调；
5. 缺的服务按名字补二进制或桩。

## 下一步建议

1. 在 SpringBoard 里 hook `bootstrap_look_up` / `xpc_connection_create_mach_service`，记录失败服务名与错误码；
2. 对照 launchd 日志（`work/phone-logs/*ldr*`）看缺哪个服务，缺失的补二进制或桩；
3. 若场景建立后仍不画，再查 `PRIV_WORK_INTERVAL` 与 CA software renderer hook；
4. 备选：把 `StartWindowServer` 触发改为直接调用 `BKDisplayIsHeadless` 之前所需的最小调用序列。

## 调试手法（已验证）

- 内核日志：`oem log` 后读 loader 里 `kernel returned: log at <addr>, <N> bytes`，再 `oem read <addr> <N>` → `get_staged`；
- 截图：`oem screenshot`（内核停止且 loader 活着时可用），1440×3200×4；
- dyld 抽取/反汇编：`work/tmp/dsc_extract2.py`、`dsc_disasm.py`、`dsc_funcs.py`（缓存复制到 `/root/mu/dsc-cache` 再跑）；
- 异常原因：注入库 interpose/`NSSetUncaughtExceptionHandler`（`work/tmp/ishtarlog.c`）。

## 铁律

- 只写 `ramdump`；绝不碰 boot/userdata；
- 回安卓：`fastboot reboot`（或用户手动）。

**2026-11-19 00:05（离线准备）**

- **PIE 基址 bug 修复**：主可执行文件（backboardd/SpringBoard）的运行时基址就是 `_dyld_get_image_header(i)`，**不能再加 slide**（加了会 SIGILL）。共享缓存里的框架（BackBoardServices 等）用 header+slide 是对的。
- 监听安装函数 backboardd `0xa360`：直接调用会 **SIGABRT**（需要主线程上下文）；已改为 `CFRunLoopPerformBlock(CFRunLoopGetMain(), kCFRunLoopCommonModes, ^{...}) + CFRunLoopWakeUp` 调度，编译通过并已打进 `root.apfs`（dylib 72）。
- `GSRegisterPurpleNamedPort("com.apple.backboard.display.services")` 返回 0x7b0b（注册成功），说明 GraphicsServices 可用，只差监听安装的执行上下文。

**2026-11-19 01:00（方向传感器实验）**

- 确认 `StartWindowServer` 里阻塞的 dispatch_once 块初始化的是 **`BKOrientationManager`**（通过读 backboardd 字面量 class ref 得到），它依赖加速度计/方向数据；
- 内核新增 **`SweetHIDMotion`** 服务（Sensor page / `kHIDUsage_Snsr_Orientation_DeviceOrientation`），并在 `KernelConfigTables.cpp` 注册匹配项；backboardd 已会打开它（`SweetHIDMotion open by IOHIDEventServiceUserClient -> 1`）；
- 但 **定时器没跑**（无 `motion events` 心跳）：`IOTimerEventSource` 挂在 `_hidWorkLoop` 上未触发；
- 尝试过内核线程版本（成员访问权限编译失败），下一步改为 **类内静态成员线程函数** 或把 source 加到 `gIOWorkLoop`；
- 另：`IOMobileFramebuffer` 的 selector 9/72 目前仍未被 CA 调用，说明 CA 还没到那一步。

产物：`payload-motion6.bin`（含 SweetHIDMotion + 心跳日志）。

**2026-11-19 00:45（定位到 initWith… 级别）**

- 反汇编确认：`0x7c824` 处的 `dispatch_once` 块只是 `objc_alloc_init(BKOrientationManager)` + 存全局（单例 getter）；
- 因此阻塞发生在 **`-[BKOrientationManager init…]` 内部**（不是事件缺失，也不是我们的假传感器）；
- `init` 里很可能 `dispatch_sync` 到主队列/另一队列，而主线程正卡在 `mach_msg`（等 XPC），形成环；
- 假方向传感器 `SweetHIDMotion` 能被 backboardd 打开（`open by IOHIDEventServiceUserClient -> 1`），但没有解除阻塞（心跳日志被早期日志窗口挤掉，无法确认线程是否运行）。

**下一步**：找到 `BKOrientationManager` 的 init 方法反汇编（ObjC 方法表 → 类名/selector → IMP），确认它 `dispatch_sync` 到哪个队列、等什么；然后从注入库在该队列提前投递或在 init 前把依赖准备好。

**2026-11-19 20:05（根因定位：backboardd 的 HID 系统启动卡住）**

- backboardd 启动日志停在：
  ```
  [Common] start HID system...
  [Common] start HID system open...
  ```
  之后不再有任何 HID 相关日志——**HID 事件系统服务器从未起来**；
- 因此所有 HID 客户端永久阻塞：
  - 我们注入的 `libhakios` `input_thread`（源码注释就写着 “this waits until the server (this very program) answers”）卡在 `io_hideventsystem_open`（mach_msg 等回复）；
  - `StartWindowServer` 里 CoreBrightness 创建 HID 客户端时同样卡在 `io_hideventsystem_open`；
  - 所以后面所有“显示服务/窗口服务/SpringBoard 同步 XPC”问题都是这个的下游后果。
- 线程采样看到反复出现的链：`mach_msg ← io_hideventsystem_open ← IOHIDEventSystemClientCreateWithType ← (IOHIDEventSystemCreate/_IOHIDServiceCreate)`；
- 内核里 `kIOHIDEventSystemConnectType = 3` 只在 IOHIDShared.h 定义、**没有任何实现使用**；我们的 `IOHIDEventService::newUserClient` 只接受 `kIOHIDEventServiceUserClientType`，其余直接走 super（返回不支持）。
- 已修并验证：`/chosen display-scale` 现在会发布（`ishtar-fb: display scale 3 published`）——此前因为 `gFBScale` 默认 0 而从未写入，MobileGestalt 读到 scale 0。

**下一步**：在内核实现 `kIOHIDEventSystemConnectType`（3）的 user client（系统级事件队列连接），让 backboardd 的 “start HID system open...” 能完成；这是解锁一切（窗口服务→显示服务→SpringBoard）的关键一步。

**2026-11-19 23:30（HID 死锁已破，卡在 SystemWake）**

- **HID 根因确认**：内核 `clientMemoryForType` → `IOSharedDataQueue::getMemoryDescriptor()` → `IOMemoryDescriptor::withAddress()` 挂死。禁掉内核 HID 服务（`sweetnohid=0`）后：
  ```
  start HID system open ready in 0.18s / HID system ready in 0.18s
  ```
  HID 系统正常，`StartWindowServer` 自然执行，SpringBoard 不再卡 `BKSDisplayGetMainScreenInfo`。
- 新卡点：backboardd 在 `StartWindowServer` → CoreBrightness 之后 **每 30 秒崩溃重启**；
  原先 `EXC_BREAKPOINT` 在 `SystemWake+0x47cc`（`brk #0`），其上方日志显示 `IOPower:/IOPowerConnection/IOPMrootDomain -> none`（找不到电源根域）。
- 运行时把 `SystemWake+0x47cc` 的 `brk #0` 改成 `ret` 成功（`wprot mode 1 kr 0x0`），SIGTRAP 消失，但随后 SIGBUS（SystemWake+0x840c）——说明 SystemWake 真的依赖缺失的根域，不是可忽略的断言。
- **修正了两个长期 bug**：① 共享缓存镜像基址必须用 `header + offset`（不能再加 slide，之前 mprotect 全失败）；② `ishtar_make_writable` 成功返回 1，判断写反了。
- 结论：下一步要在内核里让 `IOPMrootDomain` 出现在 IOPower plane（或补齐 SystemWake 需要的属性），而不是继续打补丁。

**2026-11-19 21:30（稳定基线 + 平台专家缺失）**

- **稳定基线已确认**（`payload-nohid2.bin` + 干净 root，`sweetnohid=0`）：
  ```
  HID system ready 0.17s → StartWindowServer 自然执行 → main display info (1125x2436)
  SpringBoard 不再卡 BKSDisplayGetMainScreenInfo（0 次）
  ```
  唯一崩溃：backboardd 每 30 秒 `EXC_BREAKPOINT @ SystemWake+0x47cc`（`brk #0`），launchd 重启，循环。
- **根因**：`IOService::getPlatform()` 返回 **0** —— 这台机器的启动路径从未调用 `IOPlatformExpert::start()`（`GenericARMPE::start` 没被 probe/start），所以 `PMInstantiatePowerDomains()` 从未执行，`IOPMrootDomain` 根本不存在。用户态两种查询都验证为 0。
- 试验记录（不要再走）：
  - 把 `brk #0` 改 `ret` → SIGTRAP 变 SIGBUS（SystemWake+0x840c），说明是真依赖；
  - nop 掉 CoreBrightness 调用 SystemWake 的 `bl` → 崩到 CoreBrightness+0xd3d34；whack-a-mole；
  - 在 `hakios_mini_start` 里创建 `IOPMrootDomain` 并 attach 到 `IOResources` → **内核 panic**（不要 attach 到 IOResources）；attach 到 `getPlatform()` == NULL。
- **下一步**：让平台专家真正 start（给 DT 补 `IOPlatformExpertDevice` 节点 / 手工实例化并 `setPlatform()`），这样 `PMInstantiatePowerDomains` 会跑，`IOPMrootDomain` 出现，SystemWake 才能过。

**2026-11-19 21:50（IOPMrootDomain 尝试记录）**

- `IOService::getPlatform() == 0`：**IOKit 引导从未启动平台专家**（bsd_init 里没有 `IOService::start`/匹配流程，显示/HID 都是 hakios 代码手工启动的）。
- 尝试过：
  1. `IOPMrootDomain` attach 到 `IOResources` → **panic**；
  2. `new GenericARMPE (init only)` 作为父节点挂 `IOPMrootDomain` → **panic**（`start()` 依赖已启动的平台状态）。
- 结论：必须先走**正规引导**——创建 `IOPlatformExpertDevice` nub 并 `GenericARMPE::start(nub)`（这样 `PMInstantiatePowerDomains` 会在 `IOPlatformExpert::start` 内自动执行），而不是手工拼 root domain。
- 稳定基线（当前）：`payload-nohid2.bin` + 干净 root + `sweetnohid=0`：
  `HID system ready` → `StartWindowServer` 自然执行 → `main display info 1125x2436` → backboardd 因 `SystemWake+0x47cc` SIGTRAP 每 30 秒重启，SpringBoard 不再等 BKS。

**2026-11-19 22:50（StartIOKitMatching 试验）**

- 找到并验证了缺失的引导调用：ARM 上 `StartIOKitMatching()` 由 `PE_lockdown_iokit()` 触发，本移植从未调用。
- 在 `hakios_mini_start` 里调用 `StartIOKitMatching()` 后：
  - **平台专家真的启动了**：`GenericARMPE: platform "device-tree"`；
  - `IOPMrootDomain` 被创建（`PMRD: joinAggressiveness IOPMrootDomain …`）；
  - 但立即 **panic**：`IOPMrootDomain.cpp:3805 Assertion failed: lastSystemMessageType == kIOMessageSystemWillPowerOn`（本移植没有睡眠半程，直接收到 HasPoweredOn）。
- 放宽该断言后：内核在启动平台专家时 **挂住**（平台 start 里的 `IOSecureBSDRoot()` 等一个本内核不发布的服务——hakios 代码最初就是为了绕开它才手工启动显示/HID 的）。
- 手工创建 `IOPMrootDomain`（attach 到 IOResources）+ 放宽断言：仍不稳定（此次还看到偶发 PSCI 启动 core 700 失败）。
- 稳定基线仍是：`payload-nohid2.bin`（HID 禁用、无 IOKit matching）+ 干净 root。

**下一步建议**：在 `GenericARMPE::start` 里给 `IOSecureBSDRoot()` 等待加 boot-arg 跳过（`iokit_nosecurebsdroot=1`），然后开 `StartIOKitMatching()`——这样平台专家完整启动、`PMInstantiatePowerDomains` 正常执行、`IOPMrootDomain` 以正确状态出现，SystemWake 才能过。

**2026-11-19 23:20（启动顺序纠正：StartIOKitMatching 的位置）**

官方 ARM 顺序：
```
PE_init_platform: InitIOKit + ConfigureIOKit
machine_lockdown -> PE_lockdown_iokit -> StartIOKitMatching   ← 关键
   -> GenericARMPE/AppleARMPE start -> PMInstantiatePowerDomains -> IOPMrootDomain 注册
bsd_autoconf: kminit + IOKitBSDInit
bsd_init: IOFindBSDRoot -> vfs_mountroot -> IOSecureBSDRoot(等平台专家, "SecureRootName") -> VFS_ROOT -> devfs
bsdinit_task -> load_init_program(launchd)
```
我们原来的错误：
- `osfmk/kern/startup.c` 里 `PE_lockdown_iokit()` 被注释（"hangs"），于是**匹配从未发生**；
- 后来把 `StartIOKitMatching()` / 手工平台专家放到 `hakios_mini_start`（bsdinit_task，**bsd_init/devfs 之后**）——晚了一整个阶段，而且此时注册表/手工驱动半初始化，直接挂死；
- 结果：无平台专家、无 IOPMrootDomain → SystemWake `brk #0` → backboardd 每 30s 重启。

已修正（`payload-start2.bin`）：
1. `startup.c` 在 `machine_lockdown()` 后直接调 `StartIOKitMatching()`（跳过会挂的 `PE_lockdown_iokit` 本体）；
2. `GenericARMPE` 实现 `"SecureRootName"` 返回 success、放宽 IOPMrootDomain 顺序断言、`ishtar_pm_report()` 打印 platform/PMroot；
3. `hakios_mini_start` 不再做平台启动。

待测：冷启动 + `payload-start2.bin`，预期日志 `ishtar: StartIOKitMatching` → `matching done, platform … PMroot …` → `GenericARMPE: platform "device-tree"`。


## 2026-11-20 凌晨：主屏达成 + 触控链路（进行中）

### 里程碑
- **SpringBoard 主屏出来了**。根因：注入的 libishtarlog.dylib 里 getpid 的 dyld interpose 造成
  dlsym→getpid 无限递归 → backboardd 每 30 秒 SIGILL 自杀。去掉该 interpose 后主屏正常。
- 显示屏链路确认：backboardd 自己 present `BKDisplayRenderOverlayAppleLogo`/`Spinny`，
  `MiniIOMobileFramebuffer: swap 1 (#0)` 走我们的驱动。

### ishtar 触摸硬件（FocalTech，Android DT 实测）
| 项 | 值 |
|---|---|
| 控制器 | FocalTech "fts"（驱动 5.2.22，SPI，固件 st_fts_m1.ftb） |
| SPI 引脚 | MISO=gpio0、MOSI=gpio1、CLK=gpio109、CS=gpio107（QUP2 SE0，0x880000，mirb） |
| INT / RESET | gpio118 / gpio117 |
| TLMM | **0x0f100000**（0x0f000000 是 XPU 保护区，访问→高通 CrashDump） |
| 供电 vdd | RPMh **LDOB12**，cmd-db 解析地址 = **0x40a00** |
| 供电 avdd | PM8008i L7（I2C 0x9，SE 0x988000，regulator@4600） |
| cmd-db | 0x81c60000（**内核 I/O 窗口之外，内核读不到**，loader 能读） |
| RSC | apps_rsc@17a00000，drv@2 = 0x17a20000，tcs-offset 0xd00 → **TCS 0x17a20d00** |

### 代码状态
- 新驱动 `bsd/dev/hakios.fts_ishtar.c`：从 redwood 的 hakios.goodix.c 克隆，改板级常量；
  通过 `#include` 编进 `hakios.input.c`（conf/files 改动不生效，注意）。
- boot args：`touchscreen=1 touch_ishtar=1`；驱动线程延迟 25s 启动便于观察。
- **panic 页调试通道**：把进度写到物理 0xF3F00000，宿主用
  `fastboot -s xnuloader oem read f3f00000 96` + `get_staged` 读取（注意地址不带 0x、长度用十进制）。
  字段：[0]=FTSP magic、[4]=step、[5]=TLMM VA、[7]=power_on、[11..12]=probe、[13]=bring_up、
  [14..16]=RPMh 状态。
- loader 新增命令：`oem touchpower`（cmd-db 查 ldob12 + 写 RPMh）、`oem touchdiag`（读 TCS/DRV 寄存器）。

### 当前卡点
- 内核写 RPMh：`[15]=0x40a00` 地址正确，`[16]=2` —— **请求未完成（等 IRQ_STATUS 超时）**。
- loader 读 TCS(0x17a20d00)：`ctl=0 irq_en=7 irq_st=0 wait=0 status=0 cmd_en=0xffff`。
- 下一步：在 panic 页加“写前/写后 TCS 快照”（ctl/irq_st/status），确认控制序列；
  若 TCS 不响应，检查是否需要先使能 DRV（RSC_DRV 寄存器）或用 AOP 代发。
- 备用：PM8008i L7（avdd）走 I2C 直写；vdd 也可尝试 SPMI。

### 产物
- `work/fd/payload-touch22.bin`（内核已带正确 LDOB12 地址，RPMh 写失败）
- `work/fd/hakios-u-boot-ishtar.img`（**旧的好镜像，继续用它**）
- `work/fd/hakios-u-boot-ishtar-touch4.img`（带 oem touchpower/touchdiag 的 loader，能启动）
- 注意：新编的 u-boot 镜像 ramdisk 里**必须同时有 payload**，否则 U-Boot 不启动、回落安卓；
  touch5 的 loader 改动导致回落，勿用。

## 2026-11-20 下午：触摸供电与 PM8008（进行中，注意风险）

### 已确认可用
- **RPMh 写序列（RSC v3）**：`0x17a20d00` 是 TCS 块基址，TCS 间隔 **0x2a0**，v3 寄存器偏移：
  WAIT 0x20、CONTROL 0x24、STATUS 0x28、CMD_ENABLE 0x2c、CMD_MSGID 0x34、CMD_ADDR 0x38、
  CMD_DATA 0x3c、CMD_STATUS 0x40、命令步长 24；完成位 = CMD_STATUS bit16 (0x10000)；
  msgid = 0x10108。已成功打开 **LDOB12（触摸 vdd，1.8V）**（panic 页 [16]=1）。
- **cmd-db 查询**：内核 I/O 窗口不含 0x81c60000；loader 里加命令后成功解析：
  `ldob12=0x40a00`、`smpg4=0x40500`、`bobb1=0x40000`、`bobb2=0x40100`。
- **PM8008（触摸 avdd=L7，3.3V）**：
  - I2C：SE 0x988000，地址 0x8（chip/MISC）和 0x9（regulators）；SDA=**gpio20**、SCL=**gpio21**；
  - MISC 总开关：地址 0x8，寄存器 **0x950**，bit0；
  - LDO 使能：base+0x46 bit7 → L7 = **0x4646**；
  - 供电输入（Android dmesg 实测）：L1/L2←pm_v6g_s4、L3/L4/L6←bob2、L5←bob2、
    **L7←bob1 3.3V**。
- 内核已能开 rails（enable+mode），`[53..55]=1,1,1`；但 **PM8008 仍无 ACK**（`[50]=0xDEAD`），
  I2C 总线电平记录槽 `[56]` 待看。

### 风险 / 回退
- 给 BOB/SMPS **写电压**（3300/3000/1800 mV）后出现 **高通 CrashDump**。以后先只用 enable+mode，
  不写电压；或先读回电压再决定。
- loader 镜像：`work/fd/hakios-u-boot-ishtar-look.img`（带 `oem cmdlook <name>` 命令，结果写入
  0xf3f00000 首两字，magic 0x4b4f4f4c）。
- 稳定可回退：`hakios-u-boot-ishtar.img` + `payload-touch39.bin`（会开 vdd+三条输入 rail，
  不写电压，不崩）。

### 下一步
1. 只读探测 PM8008：先 enable rails（不写电压），读 `[56]` 总线电平；
2. 若 SDA/SCL 都是 1 仍无 ACK：降 I2C 速度（10us 半周期）、检查 PM8008 复位脚（DT pm8008i@8 pinctrl）；
3. PM8008 通了以后：MISC 0x950 bit0 → L7 0x4646 bit7 → 再探 FocalTech SPI；
4. 芯片应答应能读到 boot ID（记在 panic 页 32..40）。

## 2026-11-20 晚间：PM8008 进展与测试方法修正

### 测试方法（重要）
- **panic 页（0xF3F00000）只在 loader 启动时清零**。用 `oem stop`/`oem run` 复用同一 loader 会看到
  上一轮旧数据，必须每次 `fastboot boot` 新 loader 再测。
- 内核里加版本号 `g_plog[52]=N`，每次构建递增，用来确认跑的是新内核。

### PM8008（触摸 avdd）现状
- 复位/使能脚 = **TLMM gpio87**（DT pm8008i_active，output-high）。拉高后 I2C 才应答。
- I2C 扫描（干净数据）：**只有 0x8 ACK，0x9 始终 NACK**。
- 在 0x8 上读寄存器 **0x4646（L7 使能）返回 0x03**；写 0x83 ACK 成功，但读回变成 0
  （写未生效或寄存器另有含义）。
- MISC 0x950 bit0（chip enable）在 0x8 上读回 1（已使能）。
- 总线空闲电平正常（SDA/SCL 都高）；加了时钟拉伸等待与 9 时钟总线恢复。

### 下一步建议
1. 查 PM8008 **bank/页选择**：regulator 寄存器可能需要在 0x8 上切 bank（0x4646 之外再加偏移）；
   参考 msm-extra `qcom/pm8008.dtsi` 与 `qcom_pm8008-regulator.c` 的 regmap 配置（16 位地址、无 bank）。
2. 若 0x8 确实是 regulator 空间：写 0x4646 后立即读回为 0，可能是 **LDO 处于 UVLO/未就绪**，
   需要先设电压（L7 电压寄存器 base+0x40 区）再使能。
3. 备选：用 PM8008 的 **reset 释放顺序**（先供电后 reset 高电平，延迟 >100ms）再试。
4. 触摸芯片 FocalTech 的 SPI 探测仍未有任何字节返回（panic 页 32..40 全 0）。

### 产物
- `payload-touch47.bin`（版本 47：L7 写 0x8 并读回验证）
- `hakios-u-boot-ishtar-look.img`（loader 带 `oem cmdlook <name>`）

## 2026-11-20 19:20：PM8008 I2C 读路径可疑

### 干净数据（版本 49，fc4a 每次重新 fastboot boot）
- 总线空闲正常（0x3），扫描只有 0x8 ACK。
- 读 L7 寄存器块 0x4640..0x4647 = **3,0,3,0,3,0,3,0**（交替，可疑）。
- 读芯片版本寄存器 0x0100/0x0101 = **0,0**（不应为 0）。
- 写 0x4646=0x83 ACK 成功，但读回 0。

### 判断
- PM8008 的 **寄存器寻址或读时序可能不对**：
  - 可能寄存器地址是 **8 位**而不是 16 位（若如此，我们发的两个字节被当成两个 8 位寄存器访问）；
  - 或读出采样时机/ACK 处理有 bug（交替 3/0 很像地址未递增）。
- MISC 0x950 读回 1 可能是巧合（8 位寻址时会落到别的寄存器）。

### 下一步（明天）
1. 试 **8 位寄存器地址**：读 `0x46`、`0x47`、`0x50`，看是否得到合理值；
2. 或写 0x4640=0x10 再读回，确认写是否落到同一地址；
3. 用示波器不可行，改用“写-读-写-读”交叉验证寻址宽度；
4. 确认后：按 pldo 电压编码设 L7=3.3V → 0x4646 bit7 → 探 FocalTech SPI。

### 当前稳定产物
- `payload-touch49.bin`（版本 49，全部探测，不写电压，不崩）
- 触摸 vdd（LDOB12）已经能开；avdd（PM8008 L7）卡在 I2C 寻址验证。

## 2026-11-20 19:35：PM8008 0x9 读仍为 0

- 版本 55（I2C 降速 50kHz + 采样延后 5us，干净启动）：
  - scan=3（0x8、0x9 地址都 ACK）
  - 0x9 的 8 位读、16 位读（0x0046/0x4646/0x0047）**全部返回 0**
  - L7 读失败（panic 页 [47]=0xDEAD）
- 结论：0x9 的“地址 ACK”可能是 ping 造成的假象；真实寄存器读不被应答/返回 0。
- 可能原因：0x9 需要特定总线条件（无重复 START）、或需要先写命令使能；
  也可能我们的读时序仍不对（无逻辑分析仪难以定位）。

### 建议下一步（换思路）
1. 用 **QUP GENI I2C 硬件控制器**（SE 0x988000）替代 bit-bang——内核里已有 GENI SPI 代码可参考，
   但需要 SM8550 的 GCC 时钟 ID（可从 Android DT 的 clocks 属性读，clocks=<&gcc 0x37> 已知一个）。
2. 或在 **loader（UEFI）** 里用 U-Boot 的 i2c 驱动访问 PM8008（U-Boot .config 里有 CONFIG_SPMI，
   查是否有 CONFIG_DM_I2C_GENI），成功后再跳内核。
3. 备选：先不管 avdd，验证触摸芯片是否真的需要 avdd（用 vdd 单独供电时读 FTS boot ID 未通过，
   但那次 MISO 配置/时序也有问题）。

## 2026-11-20 20:05：PM8008 驱动反汇编结论 + 现状

从安卓（已 root）拉出 `/vendor_dlkm/lib/modules/qcom_pm8008-regulator.ko` 反汇编：
- `pm8008_chip_enable`：`regmap_update_bits(0x950, mask=1, val=1)`
- `pm8008_regulator_enable`：
  - 电压：`base + 0x40` 起 **16 位小端 mV**（`ldrh` 后 ×1000 得 µV）
  - 使能：`regmap_update_bits(base + 0x46, mask=0x80, val=0x80)`（**只置 bit7**）
  - 之后轮询 VREG_READY
- L7 base = 0x4600（DT regulator@4600），所以：电压 0x4640/0x4641（小端），使能 0x4646 bit7。

安卓 sysfs 实测（root）：
```
pm_humu_bob1 = 3604000 µV enabled
pm_humu_l12  = 1800000 µV enabled   (触摸 vdd)
pm8008i_l7   = 3304000 µV enabled
pm8008i_l1..l6 = disabled
pm8008i-chip-en = enabled
```

### 仍然失败
- 我们按上述写：BOB1=3604mV、L7 电压 3304（小端）、使能 0x80（0x9 和 0x8 都写），
  **所有写都 ACK，但 FocalTech SPI 仍然全 0**。
- 0x9 读方向永远 NACK（只写接口），无法回读验证。
- 结论：可能 bit-bang 写虽 ACK 但 PM8008 未真正接受（时序/电平边缘），或触摸芯片另有问题；
  需要 **硬件测量（avdd 电压/SDA-SCL 波形）** 或改用 QUP GENI I2C 硬件控制器。

### 已具备的自动化能力
- 我可以自己把手机从 iOS/loader 切回安卓：`fastboot -s xnuloader oem stop` + `reboot`，
  约 25 秒后 adb 回来，不需要人工干预。
- panic 页读取：`oem read f3f00000 400` + `get_staged`；内核版本号在 `[52]`。

## 2026-11-21 21:05：触摸前置条件核查 + RPMh 读回

### 从安卓（root）拿到的东西
- **ishtar 专用触摸固件** `/odm/firmware/st_fts_m1.ftb`（139272B，FTS 55aa55aa 格式），已复制到
  `work/tmp/st_fts_m1.ftb`；配套 `stm_fts_production_limits.csv`。
- **vendor 触摸驱动模块** `/vendor_dlkm/lib/modules/fts_touch_spi.ko`（702KB，已 strip，无符号表），
  已复制到 `work/tmp/fts_touch_spi.ko`。
- 安卓 dmesg（FTS 驱动）：SPI mode 0、max 12MHz、FW VER=0x0015、CONFIG VER=0x0018、芯片在安卓下正常。

### RPMh 读命令（新实现，`rpmh_read()`）
- DRV id = **0x30000**（RSC v3 确认），DRV_PRNT_CHLD_CONFIG = **0x800c8104**。
- BOB1 电压读回 = `0x80000e14` → **3604 mV**（bit31=有效）→ **我们的 RPMh 写确实生效**。
- 但 LDOB12 读回也返回 `0x80000e14`（与 BOB1 相同）→ 读响应可能读错寄存器/命令，
  读回逻辑还需修正（v3 的 CMD_RESP_DATA 偏移或响应有效位）。

### 重要推论
- 安卓重启到 bootloader **不复位 PMIC**，所以 avdd/L7、vdd/L12 很可能在我们内核启动时本来就开着；
  BOB1 读回 3604 也支持这一点。
- 那么触摸芯片很可能是**有电的**，问题集中在 **SPI 协议/时序**，不是供电。

### 下一步（明天）
1. 从 `fts_touch_spi.ko` 的 .BTF（如有）或 Android 源码拿 vendor `fts_spi_read/write` 的确切帧格式
   （命令 0xC1/0xC0、地址、dummy、CRC16），替换我们从 redwood 抄来的实现；
2. 修正 RPMh 读响应（对比 BOB1 已知 3604 校准）；
3. 用 vendor 帧格式读 FTS 的 chip ID / FW VER，验证 SPI 通了以后再做触摸上报。

## 2026-11-21 21:10：镜像 lane 尝试 + 状态

- 版本 69：把 bit-bang SPI 的 CLK/CS 也对调（DT 函数名带 `mirb`=镜像），共 4 种组合探测，
  仍然没有任何返回字节（panic 页 32..40 全 0）。
- 目前证据链：
  - 引脚电气正常（自检：可拉低、释放为高）；
  - 芯片在安卓下正常（FW VER 0x0015，SPI mode 0 @12MHz）；
  - RPMh 写生效（BOB1 读回 3604mV）；
  - 但我们的 bit-bang SPI 收不到任何 MISO 数据。
- 结论：剩下的可能性需要硬件/协议级确认（示波器看 CS/CLK/MISO），或者改用
  QUP GENI SPI 硬件控制器（内核已有 GENI SPI 代码，需补 SM8550 GCC 时钟 ID：DT 里
  spi@880000 的 clocks = <&gcc 0x??>，可从安卓 DT 读）。

### 自动化能力（已实现）
- 每次测试后可自动切回安卓：`fastboot -s xnuloader oem stop` + `reboot`，等 adb 回来。
- 测试流程：fastboot boot 镜像 → oem ramdisk/stage/stage/oem run → sleep → oem read f3f00000 →
  get_staged → 解析 panic 页（版本号 [52]）。

## 2026-11-21 21:15：GENI SPI 探测器结果

- 映射 SE 0x880000 读寄存器（版本 70）：
  - GENI_FW_REVISION_RO = **0x102**（>>8 &0xff = 1 → SPI 协议固件有效）
  - GENI_IF_DISABLE_RO = **0x1** → **FIFO 接口被禁用**（该 SE 只支持 GSI/DMA 模式）
  - SE_HW_PARAM_0 = 0x201029e4（FIFO 深度字段有效）
  - GENI_STATUS = 0
- 结论：SE 时钟是开着的（bootloader 留的），但 **FIFO SP​I 不可用**，要用 GENI 必须实现 GSI DMA ——
  工作量大；bit-bang 仍是当前唯一可行方式。
- 触摸芯片在 bit-bang 下依旧零响应；下一步真的需要硬件测量（CS/CLK/MISO 波形）或 GSI DMA。

### 现在的测试自动化
- `fastboot boot` 新 loader → stage → run → 读 panic 页 → 自动 `oem stop` + `reboot` 回安卓。
- 内核版本号在 panic 页 [52]，当前最新 **70**。

## 2026-11-21 21:25：vendor SPI 帧格式提取（进行中）

- 已确认 `fts_read`（0x6864）/`fts_writeRead`（0x6a1c?）/`fts_write` 直接构造 spi_transfer 并调用 spi_sync。
- 反汇编显示 `fts_read` 在栈上建了两个 transfer：tx/rx 同缓冲，第二个小缓冲在 sp+0x58，
  另有长度字段在 sp+0x80；最多重试 3 次。
- 官方协议参考（网上）：
  - FocalTech `fts_io.c`：`fts_write_read_u8ux(cmd, FW_ADDR_SIZE, addr, data, len, DUMMY_BYTE)`，
    SPI 读命令 `FTS_CMD_HDM_SPI_R`；读时有 dummy 字节，最后 2 字节是 CRC16。
  - 上游 Linux `ft3683g_spi_read`：`crc_ccitt(0xffff, ...)` 校验。
- 下一步：按上述协议重写我们驱动的 `focaltech_read/write`（命令 0xC1/0xC0、地址 2 字节、
  dummy、CRC16），再读芯片 ID/FW VER 验证。

### 备选路径
- 实现 GSI DMA 版 GENI SPI（SE 0x880000 FIFO 被禁用）。
- 硬件测量 CS/CLK/MISO。

## 2026-11-21 21:15：对照实验（GPU/电源）

- 新增 boot-arg：`touch_nopower=1`（完全不动电源/PM8008）、`noadreno=1`（不初始化 Adreno）。
- 版本 72 用 `touch_nopower=1 noadreno=1` 干净启动：SPI 帧读数仍是 **全 0xFF**（MISO 空闲高，芯片不驱动）。
- 结论：
  - **不是 GPU 或我们的电源写操作干扰**；
  - 芯片在我们内核状态下就是没工作（结合安卓下正常 → 很可能 ABL 重启后 PM8008 供电被关，而我们没能真正打开它）。
- 下一步（确定性路线）：**用 U-Boot 的 GENI I2C 驱动去操作 PM8008**：
  - U-Boot 有 `CONFIG_CMD_I2C`、`CONFIG_DM_I2C`，但 `CONFIG_SYS_I2C_GENI` 未启用，需要开；
  - 在 `cmd/hakios.c` 加子命令（如 `hakios pm`）用 dm_i2c 读写 PM8008，把结果写到 0xF3F00000，
    宿主用 `oem read` 读取；
  - 成功打开 L7 后再跳内核，就能确认触摸芯片是否应答。

## 2026-11-21 21:35：FTS 协议确认 + 复位极性修正 + PM8008 不稳定

- 从上游 FT3683G 驱动确认 SPI 读帧格式（与我们的 `focaltech_read` **完全一致**）：
  tx[0]=addr、tx[1]=0xA0(READ|CRC)、tx[2..3]=len、dp=4+3=7、末尾 2 字节 CRC16；
  校验 rx[3]&0xA0。→ 协议没问题。
- **复位极性修正**：FT3683G 的 `reset_gpio` 是 **高电平有效**（GPIOD_OUT_HIGH = asserted），
  上电顺序：reset=1 → 开 vddio/vci → 2ms → reset=0 → sleep 50ms。
  我们把驱动里的 PIN_RESET 逻辑全部反转（版本 73），但 SPI 仍全 0xFF。
- 版本 74：在 0x8/0x9 上做干净的读-改-写-读（延时 20ms），**四个标记全 0** →
  这次启动 PM8008 完全不应答（之前有几次 scan=3）→ PM8008 的 I2C 是否可用**不稳定**，
  取决于其供电/上电顺序。
- 结论：卡点仍是 PM8008 供电时序，需要可靠 I2C（U-Boot GENI I2C）或硬件测量。

## 2026-11-22 00:05：ABL 会切断触摸供电 + RPMh 写已验证

1. **loader 阶段 INT 测试**（新增 `oem inttest`）：在 ABL 刚启动 U-Boot/loader、内核还没跑时，
   把触摸 INT（gpio118）设成下拉输入，读到 **0**。
   → 说明 **ABL/重启后触摸芯片本来就没电**，必须由我们打开 L7。
2. **RPMh 写验证**（版本 78）：BOB1 写 3000mV 后读回 `0x80000bb8`（=3000mV），恢复 3604 后读回
   `0x80000e14`（=3604mV）→ **我们的 RPMh 写确实生效**（RSC v3 + TCS 0x17a20d00 序列正确）。
3. 即便同时使能 **BOB1(3604) + SMPS G4(1200) + BOB2(3064) + LDOB12(1800)**，
   PM8008 在 0x8/0x9 上仍 **完全不应答**；gpio87 高/低两种极性都试过。
   → PM8008 的 VIN/VIO 很可能来自 DT 里没有列出的别的供电，或者 ABL 把它彻底断电。
4. 下一步（确定性最高）：**在 U-Boot 里用 GENI I2C 驱动操作 PM8008**：
   - 需要启用 `CONFIG_SYS_I2C_GENI` 并重编 U-Boot；
   - 在 `cmd/hakios.c` 加子命令，通过 dm_i2c 读写 PM8008，把结果写到 0xF3F00000；
   - loader 阶段先做 RPMh（打开 rails）再做 I2C，成功打开 L7 后再跳内核。

## 2026-11-22 01:25：U-Boot GENI I2C 打通，但总线本身不通

1. 在 U-Boot `cmd/hakios.c` 实现 `hakios pm`：RPMh 开 rails → dm_i2c 读写 PM8008 → 结果写 panic 页；
   bootcmd 改为 `hakios pm; hakios load; hakios boot`，loader 遇到 panic 页魔数 0x504d4831 时不再清空。
2. 实测结果：
   - I2C 总线枚举成功（1 条），找到 `i2c@988000`；
   - **RPMh 写在 U-Boot 里也生效**：BOB1 读回 0x80000e14=3604 mV，LDOB12=0x80000708=1800 mV 且 enable=1；
   - 但 `dm_i2c_probe` 对 **0x8、0x9（PM8008）和 0x42（fsa4480，已知存在）全部超时 -110**。
   → 结论：**U-Boot 里的 GENI I2C 总线本身没工作**（大概率缺 SM8550 GCC 时钟/没有 pinctrl 驱动），
     不能据此判断 PM8008 是否上电。
3. 暴力尝试 gpio20/21 的 mux 功能号 0..7（修正 TLMM 步长 0x1000 后）仍无 ACK。
4. RPMh 稳压器地图（部分）：BOB1=0x40000、BOB2=0x40100、LDOB12=0x40a00、
   0x40800/0x40b00=1800mV、0x41100=3104mV、0x41600=3000mV、0x43300。
5. 下一步：在内核 bit-bang 里探测 0x42（fsa4480）——若它也 NACK，说明内核 I2C 也有问题；
   若 ACK，则总线正常、PM8008 确实没电/没使能。

## 2026-11-22 20:45：调试页（panic log）失效问题

- 现象：内核写调试标记的固定页最近读到的是 `KNUF`（boot_args 数据），换到 0xEF000000 / 0xF3F00000 /
  0xF5000000 三个地址读到的内容相同 → 说明 **panic 页通道已不可靠**（boot_args 与 payload 文件布局
  变化后与调试页重叠，或 `oem read` 读到的其实是 boot_args 区）。
- 已尝试：把 PANIC_LOG_BASE 从 `PAYLOAD_BASE + PAYLOAD_MAX_SIZE - 0x100000`（0xF3F00000）改到
  0xEF000000 / 0xF5000000，loader 里加 0xCAFEBABE 探测魔数 —— 仍未拿到干净数据。
- **教训**：不要依赖固定物理页做内核→主机的调试通道。更稳的方案：
  1. 内核把结果写进 payload 自身可用的尾部空间（在 XNUP 窗口内、文件之后、boot_args 之前）；
  2. 或让 loader 提供专用“调试信箱”区（在 loader 的 memory map 里预留，地址由 loader 通过
     `getvar` 告诉主机）。
- 功能结论（不受影响）：I2C 总线正常（fsa4480@0x42 应答）、PM8008 不响应、三路输入电源已确认并已使能
  （vdd_l7=BOB1、vdd_l3_l6=BOB2、vdd_l1_l2=S4）、gpio87 EN 实测为高。

## 2026-11-23 21:20：PM8008 确认工作，SPI 仍无响应

### 可靠的调试通道（重大改进）
- 内核日志通过 **panic 日志**转储：boot-arg `touch_panic=1` 会让触摸线程在 bring_up 返回后 panic，
  loader 的 `oem log` 会给出 "kernel returned: log at <addr>, <len> bytes"，用 `oem read <addr> <len>`
  就能读到完整内核日志（含所有 `fts:` printf）。这是目前最可靠的调试方式。
- 注意：goodix_thread 是无限循环，panic 必须在循环内部、bring_up 之后。

### 已确认的硬件事实
- 内核自己开电源全部成功：LDOB12=1800mV、BOB1=3604、BOB2=3064、SMPS G4、共 8 路 RPMh 写成功。
- **PM8008 芯片工作正常**：I2C 读 `chip enable` 返回 0x1；L7 电压写 3304 后**读回 e8 0c = 3304mV**；
  L7 使能位写入后下一轮读到 0x80（写入生效）。
- 触摸复位脚（gpio117）实测：复位后 IO=0；INT=1（高）。
- 固定 bug：引脚自检数组越界（i<5 但 4 个元素）导致的 26s 内核 panic 已修复。
- **SPI 仍然全 0xFF**：24 种引脚排列（MISO/MOSI/CLK/CS 全排列）都试过，MISO 始终不被驱动。

### 下一步候选
1. 试“复位期间 CS 保持低”的 FTS boot-ROM 进入序列；
2. 试 SPI mode 3（CLK 空闲高）；
3. 怀疑面板实际是 Goodix（同机型两种供应商）——用 Goodix 协议试读；
4. 硬件测量（示波器）MISO/CLK 是否有波形。

## 2026-11-23 22:55：复位极性修复 → SPI 开始有反应

- **根因**：触摸复位脚 gpio117 的正确语义是 **低=复位、高=运行**（小米 vendor 序列 low→high），
  之前按上游 FT3683G 改成“高=复位”，等于一直把芯片按在复位里 → SPI 永远无响应。
- 改回后立刻出现数据：
  - `cs-low reset read: 00 90 00 00`
  - `mode3 read 0xa3: 00 a3 00 00`
  - 24 组 lane 里只有 miso=gpio0 有数据，且是 **发送字节的回显**（rx[1]=tx[0]）。
- 3-wire 方式（发完命令释放数据线再读）得到全 0。
- 结论：SPI 电气已通（芯片有反应），但 **MISO 采样到的是我们自己的 MOSI**（mirb 镜像导致
  MISO/MOSI 物理互换，或 3-wire 双向），需要：
  1. 把 MOSI 驱动在 gpio0、读 gpio1 再试（组合已试得到 FF，但需配合正确帧）；
  2. 用 FTS 正确帧（0x90 boot-id / 0xA3 chip-id，7 字节偏移 + CRC）验证芯片真实回复；
  3. 若为 3-wire，读阶段必须完全释放数据线（已试，全 0 → 需要检查 pull 配置与释放时机）。

## 2026-11-23 23:20：回显来自芯片本身（不是短接）

- 短接测试：驱动 gpio1 高/低读 gpio0 → 0/0；驱动 gpio0 高/低读 gpio1 → 0/0。**两线无短接**。
- 24 组 lane 表显示：只有 clk=109 + cs=107 这一对组合时芯片才“回显”，其余组合数据恒 0
  → 说明 **CLK/CS 引脚确认正确**，数据确实从 gpio0 读回。
- 但读回内容 = 我们发送字节延迟 1 字节的回显（rx[1]=tx[0]），连发 0x90/0xA0 也原样回来。
- 复位电平对照：low → FF（芯片被按住）；high → 回显（芯片在工作，但处于回显/直通状态）。
- 下一步：
  1. 怀疑芯片处于 **boot ROM 的 loopback/直通模式**：需要 FTS 的唤醒/下载序列（0xBF 等）；
  2. 或 CS/CLK 虽对，但数据线实际是**双向 3-wire**（已试释放后读，得全 0，需检查释放时机）；
  3. 硬件测量 MISO/MOSI 波形是最后手段。

## 2026-11-23 23:45：结论——芯片是 TDDI（无 flash），卡在 boot ROM

- 网上 edt-ft5x06 补丁明确：**部分 FocalTech TDDI 控制器没有 flash，固件跑在 RAM，掉电/复位即丢失**，
  且其 **boot ROM 只在复位后很短窗口内接受命令**。
- 对照我们的现象：
  - 复位高（运行）后，MISO 返回的是我们发送字节的**回显**；
  - 复位低（按住）时 MISO 全 FF；
  - 所有 24 组引脚排列中只有 clk=109+cs=107 有反应 → 引脚没错，芯片在“活着但不正常”的状态。
- 结合安卓 dmesg：FTS 驱动每次启动都会读 `st_fts_m1.ftb`（139204 字节）并做 FW 校验/更新。
- **推断**：ishtar 的触摸芯片是 **无 flash 的 TDDI**，Android 每次开机把固件下载进 RAM；
  我们内核没有下载固件，所以芯片停在 boot ROM（回显状态），当然读不到触摸数据。

### 下一步（下阶段重点）
实现 **FTS boot ROM 固件下载**：
1. 复位后立即（<300ms）用 boot ROM 协议（PRAM 写命令，通常 0xBF/0x90 等）把 `st_fts_m1.ftb`
   的代码段按页写入芯片 RAM；
2. 下载完成后再次读 chip ID / FW VER 验证；
3. 再进入正常触摸读取（我们的 focaltech_read 帧即可）。
参考：vendor 模块 `fts_touch_spi.ko`（已 dump）里的 fw update 流程。

## 2026-11-24 23:20：引脚电气状态 + 回显确认

- 四引脚上下拉测试（复位释放后）：
  - gpio0(MISO): pull-down=0 pull-up=0 → **芯片主动把 MISO 拉低**
  - gpio1(MOSI)、gpio109(CLK)、gpio107(CS): 0/1 → 悬空
- raw16 读 0xA3：`00 a3 00 00 ...` → 第一字节 0（空闲低），第二字节恰好是发送的 0xA3，
  之后全 0 → **芯片在回显命令字节**，未进入正常应答。
- 结论：芯片活的、MISO 被驱动、CLK/CS 正确；但芯片处于“回显/未就绪”状态。
- 下一步：试 4 种 SPI 相位 + CS 每字节翻转 + FTS 唤醒命令（0x90/0xBF 序列）。

## 2026-11-24 23:20 (pins)
- gpio0(MISO) 被芯片拉低(0/0)；gpio1/109/107 悬空(0/1)。
- raw16 0xA3 -> 00 a3 00 ... 回显命令字节，未进入正常应答。
- 下一步：试 4 种 SPI 相位、CS 每字节翻转、FTS 唤醒命令。

## 2026-11-23 01:30：抓到 Android 工作驱动的真实 SPI 帧（spi tracepoint）

- Android 内核有 `spi_transfer_start` tracepoint，字段含 tx/rx 内容；设备 root 可开。
- 打开方式（adb shell root）：
  T=/sys/kernel/debug/tracing; echo 1 > $T/events/spi/spi_transfer_start/enable;
  cat /sys/devices/platform/soc/8c0000.qcom,qupv3_2_geni_se/880000.spi/spi_master/spi1/spi1.0/statistics
  然后读 $T/trace。
- 抓到的真实帧（ishtar / FTM5 SPI）：
  - 写：`a0 00 01`、`a0 00 00`、`a4 00 01`
  - 读：先发 `87`，再**单独一次 9 字节 rx**，返回 `87 00 00 00 00 00 00 00 00`
  - 读大块：`a7 9a 04` 后接 1025 字节 rx；`a7 9e 04` 后接 417 字节；`a7 00 00` / `a7 04 00` 后接大 rx
  - 命令：`fa 20 00 00 29 02`（6 字节）
- 结论：读操作是 **两段传输**（先命令字节、再纯接收，MOSI 空闲电平由驱动控制），
  不是我们之前的单缓冲全双工。下一步按此实现（CS 在整条消息内保持低）。
- 我们复刻 `a0 00 01;a0 00 00;a4 00 01;87` + 9 字节读，得到全 0；而旧的 16 字节全双工读 0xA3 帧
  能稳定得到 `01 46`，说明还有 CS/时序细节差异（vendor 每条 transfer 之间 CS 保持低，
  且 spi core 在 message 边界才拉 CS）。

## 2026-12-14 凌晨 01:45 -- 触摸链路真正打通到 bring_up 成功（重大）
- 关键突破：ts_hw_read 之前读 0 的原因有四个，逐个修掉后现在日志出现：
  ts: chip id 36 40 (ok 1), fw 04 15 (ok 1) + ocaltech: FT3681 runtime ID 36 40
  + bring_up 成功返回（不再 "no answer"）。
- 修的点（都在 bsd/dev/hakios.fts_ishtar.c）：
  1. itbang_init() 里强制 itbang_in=PIN_MISO/out=PIN_MOSI/clk=PIN_CLK/cs=PIN_CS（lane search 会改乱全局变量）。
  2. ts_hw_read/ts_fifo_read 入口先调 itbang_init()（引脚真值测试会把全局改乱）。
  3. 读寄存器改成两阶段：b_msg(tx5, 5, rx, 8)，然后自适应前导字节（rx[0]==0 时数据在 rx[1]，否则 rx[0]）。
     - chip id (0x20000000) 返回  0 36 40 ..，FW (0x20000004) 返回  4 15 ..。
  4. ts_bringup_preamble()：按安卓抓包顺序先发 C0 14 00 / C0 18 00 / 87(读9) / A7 00 00(读16) /
     FA 20 00 00 29 02 / A0 00 00 → 50ms → A0 00 01 / 87(读9)，之后寄存器读才有数据。
  5. ocaltech_probe() 加 FT3681 快路径：直接读 0x20000000 == 36 40 就返回 true
     （原 wait_valid 只认 FT3680 的 0xA3/0x9F = 56/62）。
  6. ocaltech_wait_valid 与 boot ROM 判定放宽为 56 62 或 36 40。
- 实测 payload：payload-touch19/touch20（诊断+panic）日志见 work\phone-logs\kl192/kl194.txt。
- 正常模式 payload-touch21 能起 iOS（用户确认"iOS 界面在"），但触摸仍无反应
  → 下一步要抓"运行中"的 FIFO 事件：已加 	ouch_window=<秒>（bring_up 成功后轮询 FIFO 该时长再 panic），
  构建了 payload-touch22（touch_diag=1 touch_panic=1 touch_window=25）但还没在合适时机让用户触摸。
- 注意：触摸驱动初始化很晚（约启动后 377s，iOS 用户态已起来），抓取窗口要按这个时机对齐。

### 下次一步
1. 用 payload-touch22 启动，在看到 iOS 界面后再等约 5-6 分钟（驱动此刻初始化），
   在 	ouch_window 的 25 秒内持续滑屏，然后取 panic 日志确认 FIFO 事件格式。
2. 若窗口时机难对齐，把 window 改为按绝对秒数延迟启动，或直接在 poll 线程里把最近事件写到
   0xF3E00000 页供 oem log 读取（无需 panic）。

## 2026-12-16 晚：触摸初始化根因确认（重要）
- 触摸驱动初始化在 boot 后 ~360-1070 秒才发生（bsd_init 很晚），之后的 poll 正常跑；之前用户"没反应"多半是没等到。
- touch25 panic (912s) 的 panic 消息：ok=0 probe=0 polls=31223 reports=0 bad=0 events=0 last=0；kl197 里 fts 行被 fb 日志刷掉，只有 panic 行。
- 根因：整套 FTM5 初始化（fts_bringup_preamble / 复位等 0x03 / ICR 4-wire 0x2000002d=0x02 / A0 00 01 扫描）写在 touch_diag=1 分支里，
  正常模式从 skip_diag 直接跳过 → 芯片没醒、没进 4-wire、没开扫描 → 轮询全 0。之前的"bring_up 成功"都在 touch_diag=1 下测得。
- 修复（touch27）：新增 fts3681_start() 无条件执行：bitbang_init → preamble → 复位低10ms/高 → 轮询 0x03 ready →
  写 ICR 0x2000002d=0x02 → A0 00 00/50ms/A0 00 01 → 打印 ready；g_probe_ok/g_bring_up_ok 标记补齐。
- 网络查到上游 Linux 正在合 FTM5 驱动（2026-12-03/04，Input: add STMicroelectronics FTM5 touchscreen support）：
  FTM5 寄存器 0xFA、扫描 0xA0 <mode> <settings>、8 字节事件、事件类别 byte0>>4（1/2/3/0xF），
  芯片寄存器 0x20000024=0x81 可做 system reset，chip ID 0x20000000。可作后续对齐参考（I2C 用 0x86，SPI 用 0x87）。
- 另：iDroid（tiann/iDroid）跑 iOS 的触摸是复用安卓自己输入设备直通，不适用于本裸机路径。
- 新 payload：payload-touch25（定时 dump）、touch26（事件 panic + 计数进 panic 文本）、touch27（正常路径带 FTM5 初始化）。
  kl197.bin = touch26 的 panic 日志；lg197.txt / kl198.bin 对应 touch27 轮询结果（待填）。


## 2026-12-16 晚上：上游 fts_spi 驱动确认（修正此前对抓包序列的误解）
- 来源：https://github.com/xiaomi-8550-kernel/vendor_qcom_opensource_touch-drivers (fts_spi/)
- 原先 spitrace1 抓到的序列其实是“灭屏/低功耗手势”路径，不是亮屏：
  - `A2 03 20 00 00 02` = fts_mode_handler case0（resume_bit=0、gesture_enabled=1；gesture_cmd[2]=0x20、gesture_type=0x02 双击）
  - `A0 01`（2 字节）= setScanMode(SCAN_MODE_LOW_POWER=0x01, 0)，驱动对 LOW_POWER 只写 2 字节（size=2）
  - `C0 14 00` 来自 HAL（ft_spi 源码里没有，待查）；`C0 18 00` = fts_up_interrups_mode(0)；`A7 xx xx` = LOCKDOWN_READ_CMD / framebuffer 大块读；`FA 20 00 00 29 02` = 写 IER (ADDR_IER=0x20000029)=0x02
- 亮屏路径（fts_mode_handler case1，FTS_FOD_AREA_REPORT）：
  `A0 00 01`（SCAN_MODE_ACTIVE, settings=1）→ `A2 03 00 00 00 00`（关手势）→ fts_init_sensing：`A0 00 00` → 50ms（WAIT_AFTER_SENSEOFF）→ `A0 00 01` → 开中断
- 这解释了 touch31：它重放的正是灭屏手势序列，所以只收到 `0x53` EVT_ID_USER_REPORT / EVT_TYPE_USER_GESTURE(0x02) 事件。
- touch32 的 `A0 00 00`/50ms/`A0 00 01` 缺了前面的 `A0 00 01` + `A2 03 00 00 00 00`；已据此构建 `payload-touch33`（已在校验等待，未上机）。
- FIFO 读取：先读 1 条（87 + dummy + 8B），`ev[7]&0x1F` 为剩余事件数，再一次性读剩余事件；`DUMMY_FIFO=1`、`DUMMY_HW_REG=1`。
- 手机未连接时用户反馈“屏幕跳一下文字台又归位”，且不触摸也有；用户怀疑是此前合成触摸注入的残留。当前 cmdline 无 `touch_fake`/`sweethidtest`，不作触摸证据。
- 待办：手机重新连上后，先抓一次真正的 Android 亮屏 SPI trace（确保屏幕由灭到亮），核对 HAL 的 C0 14/C0 18 等；再 boot payload-touch33 验证。


## 2026-12-16 晚（续）：同型号 ishtar 移植已跑通触摸——根因是 THP
- 发现 markakash/UniXNU-ishtar-old（Xiaomi 13 Ultra，iOS 18.7.8 到锁屏/主屏）的 PORTING.md（2026-10-26～27）：
  - 症状与我们完全一样：scan on 有 ack（43 01 a0 00 01），但 IRQ 一直低、FIFO 读到全 00、只有 force-cal/状态事件。
  - 根因：HyperOS 默认开 THP（Touch Hardware Processing，raw frame 交 THP-ALG 用户态算法），固件因此不发原生 0x13/0x23/0x33 触摸事件。
  - 解决：stock fts_enable_thp_onoff(0) = A0 00 00 → C0 21 01 → A0 00 01；之后出现原生事件，如 13 01 f5 1e bf 7c → x=792, y=3193（除以 10，1440x3200）。
  - 同样板子实测顺序：A0 00 01 → A0 00 00 → A0 00 01（stock scan），再做 THP off 序列；还需 vdd L12B 的 RPMh vote（我们已有）。他们用 GPI DMA 走 SPI；我们用 bit-bang 已能读 ID/状态事件。
  - 他们最后观察到的 IRQ 是 gpio67（DT 备注"new units: 67"），不是 118；后续需核对。
  - 新仓库 peter8889/UniXNU-ishtar 目前 touch 仍标"未开始"；peter8889/hackios-ishtar 只有 hakios.goodix.c / hakios.input.c，没有 fts 驱动。
- 已把 THP off 序列加入 fts3681_start 并构建 payload-touch34（未上机，手机未连接）。
- 参考：https://github.com/markakash/UniXNU-ishtar-old/blob/main/PORTING.md ；https://github.com/markakash/UniXNU-ishtar-old/blob/main/xnu/patches-ishtar/2019-ishtar-touch-fts-run.patch


## 2026-12-16 深夜/17 凌晨：触摸彻底打通（里程碑，用户确认“可以了”）
- touch34（加 THP off）：启动后 56 s 收到首个原生触摸事件 `13 01 57 21 51 63 00 00`（x=8535, y=25425，原始量程 14400x32000），直接证明 THP 是最后的根因。
- touch35：把 focaltech_max_x/y 从 10800x24000 改为 14400x32000；坐标按 backboardd 实际主屏 1125x2436 换算（SweetHID 也改成 1125x2436 归一化）。5 分钟统计 reports=6949 touches=6577 bad=0，中断线为高；但这版事件只进 /dev/hakios-touch 队列，没有进入 SweetHID（无 SWEET HID touch 日志）。
- touch36：focaltech_contact_update 在 DOWN/MOVE/UP 时直接调用 sweet_hid_touch()（仍保留 hakios_touch_post 队列）。用户确认“可以了”。
  - 日志证据：263 条 `SWEET HID: touch ... down/up`；487 条 backboardd `[TouchEvents] contact 0 presence: touching/none`；定时统计 reports=7076 touches=6832 bad=0 cls1=245 cls2=6587 cls3=244 cls4=9。
- touch37：干净版（cmdline 去掉 touch_dump_delay / touch_panic_event），不再启动定时 panic；当前正在手机上运行。
- 关键改动：
  - bsd/dev/hakios.fts_ishtar.c：fts3681_start 加 THP off `A0 00 00 → C0 21 01 → A0 00 01`；focaltech_max_x/y=14400/32000；坐标换算到 1125x2436；focaltech_contact_update 直接调 sweet_hid_touch；g_plog[52]=204。
  - iokit/Kernel/arm/hid/SweetHID.cpp：坐标 clamp/normalize 改为 1125x2436。
- 参考：markakash/UniXNU-ishtar-old 的 PORTING.md（THP 结论）与 Xiaomi fts_spi 驱动。
- 可选后续：多指/滑动跟手/屏幕边缘/休眠唤醒验证；清理调试打印（`focaltech: so far`、`SWEET HID: touch` IOLog）；把这些参数设为默认。


## 2026-12-17 凌晨：上滑回主屏/手势问题（touch38）
- 用户反馈“点完 WiFi 后就死机”，后澄清是“App 能点进去，但是返回不了”——不是 kernel panic，而是 iPhone X 的 Home 手势失效。当前 cmdline 没有 wifi=1，WiFi 驱动并未启动。
- 日志：touch36 期间 131 组 SweetHID down/up，66 次大幅滑动，2 次从 y≈2280 往上滑；backboardd 收到 contact 0/1 presence，但没有手势识别。
- Fuxi 参考（fuxi-ref/package/NativeHidInput.cpp）明确：iOS 从触摸事件的 FromEdgeTip 位（kIOHIDDigitizerEventFromEdgeTip = 0x800）决定 UITouch 边缘类型；不带此位 SpringBoard 的 SBHomeGesturePanGestureRecognizer / SBFluidSwitcherScreenEdgePanGestureRecognizer 会失败。原 IOHIDEventDriver 从不设置该位，Fuxi 通过 patch 补上；同时需要 DigitizerCollectionDispatch 才能多指/系统手势。
- touch38：SweetHIDTouch 新增 fFromEdge[]；触点起点距屏边 48px（约 3mm，1125x2436 坐标）内则整个生命周期（含 up）都带 0x800；集合 mask 取子事件并集；start 中设置 Built-In 与 DigitizerCollectionDispatch 属性。已编译并在手机上运行，等待用户验证从底部 Home 条上滑。


## 2026-12-17 凌晨：双路触摸 -> 每次单指变成两个触点（touch40，根因找到）
- 现象：单指触摸在 backboardd 里同时产生 contact 0 和 contact 1；用户底部/左右边缘上滑都被当成多指，系统手势无法完成。
- 根因：iOS 里有两个 digitizer 事件源：
  1. 内核 SweetHIDTouch（主 digitizer，sender 0x100000122，transport:SPU，reportInterval 8000）；
  2. backboardd 里由用户态 libhakios 注入的虚拟 HID digitizer（sender 0x10054D8B00000，transport:SPI，名称空、reportInterval 0）。
  用户态注入器在 `/root/mu/hakios-xnu-kernel/userland/src/inject.c`：读 `/dev/hakios-touch` 并用 `IOHIDEventCreateDigitizerEvent` / `IOHIDEventCreateDigitizerFingerEvent` 创建虚拟 HID（inject.c 约 780 行设置 Transport=SPI，849/857 行构造 Hand/Finger）。所以此前“/dev/hakios-touch 队列无人消费”的结论是错的：backboardd 的 libhakios 一直在消费。
- 证据（kl218.bin / panic 于 touch39）：`touchstats 100000122-<main>` 与 `touchstats 10054D8B00000-<main>` 各有相同数量的 down/up，并分别把偶数/奇数 touchIDs 送给 SpringBoard/Preferences；`edge=1` 已正常出现（FromEdgeTip 生效），但每个物理触摸仍变成两个触点。touch39 的 panic 是 touch_dump_delay=300 计时器转储，不是故障。
- 修复 touch40：`focaltech_contact_update()` 不再调用 `hakios_touch_post()`，只调用 `sweet_hid_touch()`；`focaltech_report()` 的补 UP 循环也去掉队列投递。按钮路径保留在 `/dev/hakios-touch`，不受影响。cmdline 不再带 touch_dump_delay。
- payload：work/fd/payload-touch40.bin，19,741,536 字节，md5 `27f085bcde6fca569443d3041de7acdd`。


## 2026-12-17 凌晨：双触点确实已修好；新问题是设备被认成 iPod（Home 键 UI），上滑变成控制中心
- touch40 实测日志（lg222/lg223）：
  - `contact 0 presence: touching` 121 次，`contact 1 presence: touching` 仅 4 次；第二路虚拟 digitizer 的 `touchstats 10054D8B00000` 为 0。单指双触点已消除。
  - `system gesture stealing` 出现多次，手势已经被系统识别；但用户反馈底部上滑弹出的是“控制中心”，不是回主屏。用户确认是 Wi-Fi/蓝牙/亮度/手电筒那个控制中心面板。
- 根因：机型身份错误。当前 **xnuloader/identity.h 是 --placeholder 版本**，loader 的设备树里没有 Apple 的 identity 根属性（model/compatible/target-type/product 等）；dump 0x888400000（len 0x3b94）只看到 `hakios-placeholder`、`platform-name=t8015`、`serial-number`、`model-number=MQAC2` 等，没有 `iPhone` 字符串。`dt_identity()` 依赖的 identity_root 只剩一个占位项。
- 这种环境下 `GenericARMPE::getMachineName()` 找不到设备树的 `model`，回退为 `arm64`；`hw.machine` 不是 iPhone，MobileGestalt 就把设备当 **iPod touch（带 Home 键的 UI）**。`mg_test` 输出：
  - `DeviceClass = iPod`、`DeviceName = iPod touch`、`ProductType = arm64`
  - `HWModelStr = D63AP`、`ModelNumber = MQAC2`、`main-screen 1125x2436`、`BuildVersion 20F66`
  - Home 键机型的底部上滑本来就是控制中心，所以触发了错误的系统手势。
- 内核修复（ishtar）：`iokit/Kernel/GenericARMPE.cpp` 的 `getMachineName()` 保留 `machine_name=0` 时返回 arm64 的行为；否则在 DT 没有 model 时回退到 **iPhone10,3**（与 20F66 / MQAC2 / A1865 对应），不再回退 arm64。`home` 手势应随 Face ID 机型 UI 一起恢复。
- 构建：`make kernel -j8`（产物 15,546,816 字节；符号集检查仍像往常一样报 exit 2，但内核已生成）；payload `work/fd/payload-touch41.bin`，19,741,536 字节，md5 `9de31a3c8d630f26e2b7c0c8fabd6430`。内核中已出现 `iPhone10,3` 字符串。
- 暂未改 `PEGetTargetName` 的 D63AP / `PEGetProductName` 的 iPhone15,3 回退；这次只改 hw.machine，先验证 ProductType/DeviceClass 与 Home 手势。若 UI 仍不对，下一步再让 target/product 回退一致（D22AP / iPhone10,3）。
- 更彻底的修法：用 iPhone X 的真实 `DeviceTree.d22ap.im4p` 跑 `xnuloader/mkidentity.sh`，把真实 identity.h 编进 loader/U-Boot。`/root/mu` 下没找到 IPSW/DeviceTree.d22ap.im4p；此前只确认手机关联的固件在 ramdump 分区。当前先用内核回退做验证。
- 手机目前（用户测试时）仍在 touch40 的 iOS 运行中；切换 payload 需要 `oem stop`，会结束当前 iOS 会话。

- 更新（2026-12-17 00:4x）：已执行 oem stop → stage root.apfs → stage payload-touch41.bin → oem run。新日志 lg224.txt 头为 kernel ed39c0 / ramdisk 400000 / cmdline 10a，launchd 已在启动；手机当前运行 touch41，等待主屏后验证 ProductType 与底部上滑。


## 2026-12-17 凌晨：touch41 验证 + 真实 iPhone X identity / 新 U-Boot 镜像
- touch41 日志（lg225）：`hw.machine` 修复生效，`mg_test` 现在是：
  - `ProductType = iPhone10,3`、`DeviceClass = iPhone`（DeviceClassNumber 1）、`DeviceName = iPhone`、`DeviceClass` 已不是 iPod。
  - `HWModelStr = D63AP`（内核 fallback 还在用），`ModelNumber = MQAC2`、`BuildVersion = 20F66`。
  - 单指触摸 0 个双触点：只有 contact 0；`touchstats 10054D8B00000` = 0。
- 但用户反馈上滑仍然是控制中心，且**没有 Home 白色横条**。说明只修 hw.machine/DeviceClass 不够，系统还需要完整的 iPhone X 设备树身份（product 节点等），所以 SpringBoard 仍按 Home 键 UI 运行。
- 找到真实设备树：`work/refs2/hackios-kernel/sysimage/DeviceTree.d22ap.im4p`（iPhone X，来自 `work/imgpkg/iPhone10,3_16.5_20F66*.ipsw`）。
  生成：`xnuloader/mkidentity.sh <DeviceTree.d22ap.im4p>` => `xnuloader/identity.h`：
  - root 6 个属性：target-type `D22`、target-sub-type `D22AP`、model `iPhone10,3`、compatible、manufacturer、device_type。
  - product 61 个属性（含 display/按钮/相机/haptics 等），真实 Apple identity。
- 重新编译 loader：`xnuloader/build.sh` -> `xnuloader/loader.efi` 79,360 bytes，md5 `da33942a64ce39e36d5b0b0b85790efd`（含真实 identity，旧 placeholder 备份为 `loader-placeholder.efi`）。
- 从当前 pg4 镜像中提取出原 U-Boot（1,557,424 bytes，md5 略；与 /root/mu/u-boot-build-ishtar/u-boot.bin 的 1,557,800 不同，所以新镜像沿用 pg4 的原 U-Boot，只替换 loader/payload）。
  - 提取文件：`work/fd/u-boot-ishtar-pg4.bin`。
- 新 U-Boot 镜像：`work/fd/hakios-u-boot-ishtar-id1.img`，21,303,296 bytes，md5 `89608a81e26b6636250d067d978d8946`。
  - 使用 `tools/mkubootimg.py -d ishtar -u work/fd/u-boot-ishtar-pg4.bin -l xnuloader/loader.efi -p work/fd/payload-touch41.bin`。
  - 验证：Android boot image magic/header v1；HKUB 内 payload 19,741,536 bytes md5 `9de31a3c8d630f26e2b7c0c8fabd6430`、loader 79,360 bytes md5 `da33942a64ce39e36d5b0b0b85790efd`；U-Boot 与原 pg4 提取一致；device-tree.dtb 与 ishtar prebuilt 一致。
- 要应用完整 identity，必须重新 `fastboot boot` 这个新 U-Boot 镜像（loader 在 U-Boot ramdisk 里，不能用当前 loader 的 stage 替换）。流程：当前 iOS 里 `oem stop` -> `oem reboot` 回 Android -> `adb reboot bootloader` -> `fastboot -s 68527896 boot work/fd/hakios-u-boot-ishtar-id1.img` -> `xnuloader` 后 `oem ramdisk`/stage root.apfs/stage payload-touch41/oem run。
- 待用户确认后切换；之前仍运行 touch41（旧 pg4 loader，无白色横条，底部上滑仍是控制中心）。

- 更新（2026-12-17 00:43）：已回 Android bootloader，fastboot boot 新镜像 hakios-u-boot-ishtar-id1.img；xnuloader 正常起来，stage root.apfs + payload-touch41 后 oem run。读回 0x888400000 的 64 KB 设备树：iPhone10,3=True、D22AP=True、product-name=True、AppleARM=True，hakios-placeholder=False。说明真实 identity.h 已编进当前 loader 并写入设备树。当前 iOS 正在启动（launchd/input 已起来），等主屏后验证白色 Home 横条和底部上滑；mg_test 的 HWModelStr 等字段可等用户测试时再拉日志核对。

- 最终确认（2026-12-17，本次启动后）：用户回复“好了”。新组合 hakios-u-boot-ishtar-id1.img（真实 iPhone X identity loader）+ payload-touch41.bin + root.apfs 验证通过：iOS 出现白色 Home 横条，底部上滑回主屏/手势恢复正常。本次启动日志（lg227）mg_test 也确认 HWModelStr=D22AP、ProductType=iPhone10,3、DeviceClass=iPhone、DeviceName=iPhone。根因链：旧 pg4 loader 的 identity.h 是占位版 → 设备树无 model/target-type/product → hw.machine 回退 arm64 → MobileGestalt 认成 iPod（Home 键 UI）；只修 hw.machine 不够，完整真实 identity 才恢复 Face ID/Home 条 UI。手机当前仍在 iOS，未再重启。
