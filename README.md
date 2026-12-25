# hackios iOS 16.5 on Xiaomi 13 Ultra (ishtar / SM8550)

在 Xiaomi 13 Ultra（ishtar / SM8550 / Adreno 740）上，用 U-Boot payload + `fastboot boot`
引导 **未修改的 iOS 16.5（iPhone X, 20F66）用户态** 的工作副本。

本仓库是 [oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel)
的源码快照（保留原有 LICENSE / NOTICE），并加入了 ishtar 移植相关改动与成品：

- `ishtar/hakios.fts_ishtar.c` — 触摸驱动（ST FingerTip FTM5 over GENI SE8 + GPI DMA、PM8008 L7、RPMh votes）
- `ishtar/SweetHID.cpp` — 触控 HID 设备（SweetHID）
- `artifacts/` — 目前可启动组合的内核、root volume、payload 与 U-Boot 镜像

## 目录

| 路径 | 说明 |
| --- | --- |
| `xnu/` `drivers/` `devices/` `socs/` `configs/` `xnuloader/` ... | 上游 kernel/xnu 源码与构建脚本 |
| `userland/` | 用户态 init / rc / 运行时脚本（源码） |
| `sysimage/` | iOS 16.5 系统镜像解包产物（**未包含在本仓库**，见下） |
| `artifacts/` | 已构建成品（见下表） |
| `ishtar/` | ishtar 特有驱动源码 |
| `NOTES-progress.md` | 移植进度与踩坑记录（历史笔记） |

## artifacts/

| 文件 | 说明 |
| --- | --- |
| `hakios-kernel` | 编译好的 XNU 内核（ishtar 触摸 / HID 版本） |
| `root.apfs` | 根卷（4,194,304 B，md5 7c1ad79d98db6dcc24f0f95230187980） |
| `payload-touch41.bin` | payload（usb + cmdline，已验证可启动） |
| `payload-geni2.bin` `payload-touch158.bin` | 其它诊断 payload |
| `hakios-u-boot-ishtar-id1.img` | U-Boot 镜像（真实 iPhone X loader identity + panic 日志页） |

## 不在本仓库内容（体积原因）

- `sysimage/` —— iOS 16.5 系统镜像解包（rootfs.dmg / cryptex / system.apfs）
- `userland/system.apfs` —— iOS 16.5 系统卷

这两部分总计约 15 GB，来自 Apple 的 iPhone10,3 16.5 (20F66) IPSW，可用仓库里的
`sysimage/unpack.sh` 自行解包重建（需要自备该 IPSW）。

## 根卷位置：日志分区（ramdump）

**根卷（root volume）放在「日志分区」里运行**：ramdump 分区（`/dev/block/sda30`，17.0 GB）。
该分区偏移 `0x100000` 处有一个完好的 APFS 容器（NXSB @ +0x20）：block_size 4096、
block_count 604,668，容器约 2.31 GiB（≈ `0x93A00000` 范围）。

- 内核 cmdline 用 `ufsroot=ramdump:0x100000:0x93a00000` 从 ramdump 分区读根卷
- **不写 boot / userdata 分区**，Android 的 userdata 未动过；唯一写入的分区是 ramdump

## 证据截图

- `docs/screenshots/01-boot-console.jpg` — UEFI/payload 日志：HAKIOS banner、arm64 payload、`mount ramfs /private/var -> ok`、`execve /sbin/launchd.ios`
- `docs/screenshots/02-apple-logo.jpg` — 内核接手后的 Apple 启动画面
- `docs/screenshots/03-springboard.jpg` — iOS 16.5 主屏（SpringBoard 已起来）

## 快速启动（手机在 Android）

```
adb -s 68527896 reboot bootloader
fastboot -s 68527896 boot work/fd/hakios-u-boot-ishtar-id1.img     # U-Boot
# 串口变 xnuloader 后：
fastboot -s xnuloader oem ramdisk
fastboot -s xnuloader stage artifacts/root.apfs
fastboot -s xnuloader stage artifacts/payload-touch41.bin
fastboot -s xnuloader oem run
```

（原记录中 U-Boot 镜像位于 `work/fd/`，即可用）。注意事项：`fastboot -s` 串号写错会挂起；
`sweetnohid` 参数语义（见 NOTES-progress.md）。

## 说明

- 仅为个人研究/移植记录，不鼓励也未验证任何商业使用。
- 上游代码/Apple XNU 派生部分遵循各自 LICENSE（见 LICENSE / LICENSE.APSL / NOTICE）。

## artifacts 校验

```
ead3602d9e5510b9b09348f8f3ea88c4  hakios-kernel  15546944
89608a81e26b6636250d067d978d8946  hakios-u-boot-ishtar-id1.img  21303296
932caa39212654263731f67f7beeaf45  payload-geni2.bin  19723760
3c513e7c964b754254102f7333c7756f  payload-touch158.bin  19723296
9de31a3c8d630f26e2b7c0c8fabd6430  payload-touch41.bin  19741536
7c1ad79d98db6dcc24f0f95230187980  root.apfs  4194304
```
