# 试装一个发布版

**这是研究性代码。** 可能出现内核 panic 或黑屏。请留一条不依赖本驱动的退路：磁盘上保持原样不动的日常 OpenCore EFI，加上恢复模式（Recovery）。

思路是保持你日常使用的驱动不变。zip 里的 kext 只匹配伪设备 ID `ffff`，所以正常启动时它们都不会接管 GPU。U 盘上的第二份 EFI 才会给核显（iGPU）赋予这个 ID。没有 U 盘，就不会启用 XeGfx。

**应用会替你完成第 1、2 步。** [XeGfx Setup](APP.md) 会准备 U 盘并安装驱动，唯独日常 EFI 里的 `NVRAM` > `Delete` 那一行需要你自己处理。本页是手动方式，同时说明应用具体改了什么。

## 需要准备什么

- macOS 26（在 26.7.3 / 25G342 上编译和测试；用户还报告 26.7.4 / 25G429 与 26.7.5 / 25G450 可用），以及 Tiger Lake 及以后的 Intel 核显。本版本测试机是 Dell G15 5530（`8086:a78b`）；更早的一个版本也在 Alder Lake 笔记本（`8086:46a8`）上工作正常。
- 固件：从 0.1.5 起，kext 已自带 Tiger Lake 到 Arrow Lake 各代的 GuC，无需额外添加。
- 让 AMFI 接受二进制文件的方法。它们是 ad hoc 签名的，在 AMFI 完全开启时 Metal 插件不会加载，屏幕可能一直黑着。XeGfx Setup 可以用你 Mac 上生成的密钥给它们签名，从而保持 AMFI 开启：见 [APP.md](APP.md#run-the-driver-with-amfi-on)。SIP 中也必须允许加载第三方 kext。本指南不会替你改动这两项。
- `/Library/Extensions` 中至少已有一个第三方 kext：安装脚本会与现有的辅助内核集合（auxiliary kernel collection）比对，一个都没有就会中止。
- 要用亮度调节：ACPI 中需要有 `PNLF` 设备（通常是常见的 `SSDT-PNLF`）。

## 1. 在 U 盘上准备测试 EFI

把你当前能正常用的 EFI 拷到 FAT32 格式的 U 盘上，然后**只改这份副本**（最后一行除外）：

| 位置 | 改动 |
|---|---|
| `DeviceProperties` > `PciRoot(0x0)/Pci(0x2,0x0)` | 只设 `device-id` = `FFFF0000`（data）。删除 `AAPL,ig-platform-id` 以及帧缓冲相关属性 |
| `Kernel` > `Add` | 禁用 WhateverGreen、WhateverXe、NootedBlue 和 XeGuC。P 核 / E 核改用 [IntelHybridCores](https://github.com/rodgod-rr/IntelHybridCores) 替代 CpuTopologyRebuild |
| `Kernel` > `Block` | 不得屏蔽 `com.apple.iokit.IONDRVSupport` |
| `DeviceProperties` > NVIDIA GPU（双显卡笔记本） | 当 NVIDIA GPU 没有驱动时，设 `AAPL,iokit-ignore-ndrv` = `01000000`（data）；否则 Apple 的通用帧缓冲会接管它，睡眠会卡 30 秒且不出现锁屏 |
| `boot-args` | 添加 `-xegfxteste xegfxboot=1`；移除上面那些 kext 的参数。若 NVIDIA GPU 用的是 NullMoth 驱动，另加 `-nvoff nvfb=0 nvaccel=0` |
| `NVRAM` > `Delete` | **两份** EFI 都要列入 `boot-args`，否则正常启动会继承 U 盘的参数 |

## 2. 在正常启动中安装

```sh
shasum -a 256 -c XeGfx-<version>.zip.sha256
unzip XeGfx-<version>.zip && cd XeGfx-<version>
sudo bash instalar.sh ensaio             # 在临时文件夹里构建新的内核集合，什么都不安装
sudo ADHOC=1 bash instalar.sh instalar   # ADHOC=1：确认你的 AMFI 配置接受 ad hoc 签名
```

脚本会备份辅助内核集合、拷入四个 kext 和 Metal 插件，并核对原有每个 kext 在新集合里都还在。旧版移植遗留的两个 kext `NMXGPU` 和 `NMXAccel` 若存在会被移到一边。输出信息是葡萄牙语。在测试启动（U 盘 EFI）下运行时脚本会拒绝执行。

## 3. 从 U 盘启动

安装后第一次启动，以及每次更新后第一次启动，会因为重新编译着色器而很慢；每个应用首次打开时也一样。后续启动会使用磁盘缓存。如果屏幕一直黑着，长按电源键，然后不插 U 盘启动。

## Safari 中的视频

Safari 的 GPU 进程拒绝映射我们的 Metal 插件，因此 Safari 里视频走 CPU 软解。zip 包里的 `optional/XeGfxWebKit.kext` 允许该进程映射我们的文件，且仅限该进程。它依赖 Lilu。只把它加到 U 盘的 EFI 里（`EFI/OC/Kexts`，并在 `Kernel` > `Add` 中排在 Lilu 之后），**绝不要**加到日常 EFI。关闭方式：`-xegfxwebkitoff`。
在 macOS 26 上需要 OpenCore 1.0.5 或更新（已用 1.0.8 测试）。0.1.4 和 0.1.5 里附带的版本会被所有 OpenCore 版本以 `Invalid Parameter` 拒绝；请用 0.1.3 或更后续版本里的那一份。

## 显示 mux 切换（beta）

适用于带显示 mux 的笔记本、固件处于混合模式、且已安装 NullMoth 3.3～3.4.1 的机器。仅在一台笔记本上测试过。请先保存好工作。

1. 安装 zip 文件夹里的两个 kext。XeGfx Setup 的 **Mux Switch** 标签页做的也是同一件事。

   ```sh
   sudo ADHOC=1 bash instalar.sh mux        # 或 ASSINA=<你的签名脚本>，同第 2 步
   ```

   只有 `NVRM.kext` 和 `NVRMFB.kext` 内部的程序会改动。如果 macOS 提示扩展已更新，请允许并重启。NullMoth 更新后需要重新执行一次。
2. 把 `xegfxmux=1 nvfbmuxpanel=1 nvrmmux=1 nvrmacpibl=1` 加入启动参数，**先在 U 盘上试**：`nvrmacpibl=1` 会让部分笔记本无法启动。少了最后两个参数时，面板会有画面但没有背光。
3. 重启，然后用 **Mux Switch** 标签页或 `sudo /Library/XeGfx-G15/xegfx-mux nvidia` 切换。

撤销：`sudo bash /Library/XeGfx-G15/instalar.sh mux-voltar`，然后重启。如果 Mac 起不来，请从 U 盘启动，或先加 `-nvoff`。
这两个 kext 是按 PolyForm Noncommercial 许可证修改的副本，并非 NullMoth 制作或支持：遇到问题请告诉我们，不要找他们。

## 回退（卸载）

`sudo bash instalar.sh voltar` 会移除全部内容并重建内核集合。从恢复模式执行：`bash "/Volumes/<data volume>/Library/XeGfx-G15/instalar.sh" voltar "/Volumes/<data volume>"`。

## 反馈测试结果

在测试启动下，用应用里的 **Send report…**，或执行 `bash report.sh > report.txt`，然后提交一份[测试报告](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/new/choose)。报告会去掉序列号、UUID 和用户名；发帖前请先自己看一遍。失败和成功一样有价值。

驱动加载时**不要**运行 `spindump` 或 `stackshot`：它们曾让另一台 G15 内核 panic。

| 启动参数 | 作用 |
|---|---|
| `-xeintelfbnomodes` | 只保留固件提供的分辨率和刷新率 |
| `xegfxmux=1` | **beta，需要更多测试（仅在一台 Dell G15 5530 上测过）。** 针对带显示 mux、且固件设为混合模式的笔记本：在 macOS 运行期间把内建屏幕切到 NVIDIA GPU 或切回。`sudo /Library/XeGfx-G15/xegfx-mux nvidia` 会切换并要求输入屏幕上显示的数字，只有确认后屏幕才留在 NVIDIA，否则会自动切回。`sudo /Library/XeGfx-G15/xegfx-mux intel` 切回 Intel，`/Library/XeGfx-G15/xegfx-mux status` 查询当前位置；重启后总是从 Intel GPU 开始。若屏幕已点亮但 20 秒内无画面，会自动切回。它需要 zip 里的两个 NullMoth kext 和另外三个启动参数：见 [显示 mux](#display-mux-beta)。使用官方 3.4.1 时命令会提示并不做任何改动。手动方式：`sudo sysctl debug.xefb_mux=1`（关闭面板供电和链路）或 `2`（保留链路）放行面板，`0` 切回；经过 `debug.xefb_mux_back` 秒（20）后会自动切回。`3` 和 `4` 作用相同，同时通过 NVIDIA 定义的 ACPI 方法 `MXDS` 和 `MXDM`（Advanced Optimus 等）切换 mux。`debug.xefb_mux_info` 显示执行结果，`ioreg -l \| grep XeFBMuxSwitch` 可查看是否找到 mux 以及指向哪边。固件设置本身永不改动。**首次尝试前请保存好工作。** 如果你测试了，请在 issue 里告诉我们：机型、两块 GPU、`status` 的输出以及你看到的现象 |
| `xegfxboost=1` | 桌面画面掉帧时提高 GPU 最低频率，在最后一帧后 200 ms 降回（默认关闭）。大于 1 的值同时是以毫秒为单位的上限：持续掉帧更久的负载（如视频）在结束前不会继续拉高频率。无需重启即可调整：`sudo sysctl debug.xeaccel_boost=1`、`debug.xeaccel_boost_max_ms` |
| `xegfxpm=1` | 睡眠前让 GPU 下来、唤醒后再拉起，适用于会切断 GPU 供电的睡眠（S3）以及 GPU 丢失的唤醒。默认关闭；测试机上至今验证了三次 Deep Idle 睡眠和一次维护唤醒，尚未在 S3 或休眠上试过。`xegfxpm=2` 还会在屏幕进入 DC9 后向 macOS 请求 GPU 的 PCI 功能进入 D3；可用，但目前尚未发现收益。`sudo sysctl debug.xegfx_pm=1`（或 `2`）无需重启即可生效；`debug.xegfx_pm_test=2` 可在清醒状态下试跑；`debug.xegfx_pm_info` 查看状态 |
| `xeintelfbpipemisc=1` | 按 Linux 的设置方式对 pipe 取整并保留精度，用于改善 6 bit 面板（display 12 和 13）上的渐变色带；`debug.xefb_pipe_misc` |
| `xeintelfbhidpi=1` | 实验性：最多五个大于面板分辨率的桌面，由显示引擎缩放到面板，从而让 macOS 以 2x 绘制（1080p 面板上「看起来像 1600x900」）。仅支持 Tiger Lake 与 Alder/Raptor Lake-S 的内建面板；预留约 32 MB；进入或退出这类档位时面板会黑一两秒 |
| `xegfxagdc_fbcapex=0` | 把色彩配置、夜览和 gamma 交回 GPU 处理。默认由显示引擎在 Tiger、Rocket、Alder 和 Raptor Lake 上应用；颜色不对时可试此项 |
| `-xeintelfbnopipetiming` | 当 EDID 里没有合适的时序时，不从显示硬件读取面板时序 |
| `-xeintelfbnobl` | 不提供亮度控制 |
| `xeintelfbaux=1` | 适用于通过显示线缆（AUX）而非 PWM 信号调节亮度的面板，多数 OLED 属于此类。仅在固件未留下运行中的 PWM 时才查找；默认关闭，尚未确认可用 |
| `xeintelfbblmin=<0-64>` | 最低亮度，单位为 1/255（默认 13，除非固件表另有指定） |
| `-xeintelfboff` | 面板继续由 Apple 基础帧缓冲驱动 |
| `xeintelfbpower=<bits>` | 启动时的屏幕电源设置，取值同 `debug.xefb_power`（见 CHANGELOG 0.1.1）；G15 上为 249881。Alder/Raptor Lake-P、U、H、N：98304 在睡眠时关闭面板；229376 还启用 DC9，**目前仅在两台笔记本上验证通过**（Latitude 7430 `46a8`、ROG Zephyrus M16 `46a6`）：只在睡眠本来已正常的机器上尝试，并先用 `sudo sysctl debug.xefb_power=229376` 临时设置，重启即失效 |
| `-xefbsleep` | **允许系统睡眠**：不加它时帧缓冲会禁止睡眠（日志里出现 `sleep forbidden`）。它还会记录睡眠路径和 IOGraphics 握手；`sysctl debug.xefb_sleep_info`。笔记本本身必须能睡眠：在缺少或损坏 S3 的机器上，测试机使用 [S0ixStandby](https://github.com/labrouss/S0ixStandby)（Deep Idle；`ioreg -rd1 -c IOPMrootDomain \| grep DeepIdle` 应显示 `Yes`）。与之配合时仍要保留 `-xefbsleep`，并保持其 `-s0ixgpureset` 关闭。**真正的 S3 睡眠目前尚不支持**，即使在 S3 能工作的机器上也是如此：S3 会切断 GPU 供电，而 XeGfx 不会在之后重新启动 GPU（`pmset -g log` 里是 `Wake from Normal Sleep`；Deep Idle 则是 `Wake from Deep Idle`）。休眠同理 |
| `xegfxdual=0\|1` | 双显卡模式（见 README）：不写 = 自动，0 = 关闭，1 = 开启；`debug.xeaccel_dual` |
| `-xegfxnoflip` | 把每一帧合成结果拷贝到面板，而不是直接扫描输出（0.1.3）；`debug.xeaccel_iop_xe_flip` |
| `-xegfxnochunk` | 逐页处理 GPU 对象页，不使用清零预留区（0.1.3）；`debug.xegfx_vm_chunk`、`debug.xegfx_vm_pool` |
| `xegfxvideo=0` | 禁用 Intel 视频解码器与编码器 |
| `-xegfxnovp9` | 不上报 VP9 硬件解码 |
| `-xegfxwebkitoff` | 保持 XeGfxWebKit 关闭（仅在其被加载时有效） |

---

译文说明：中文版供阅读参考，命令、参数名与链接均保持英文原样；若与原文有出入，以 [官方 INSTALL.md](https://github.com/rodgod-rr/XeGfx-intel-drivers/blob/main/docs/INSTALL.md) 为准。
