# AppleALC — H3C MegaBook 14 (Lunar Lake + ALC897) 定制分支说明

> **分支**：`h3c-megabook14-lnl`（基于上游 [`acidanthera/AppleALC`](https://github.com/acidanthera/AppleALC) `master` @ `ff01db2`）
> **实机验证环境**：H3C MegaBook 14（Intel Core Ultra 5 228V / Lunar Lake）· **macOS 26.7.3 Tahoe (`Darwin 25.6.0`, Build `25G342`)**
> **配套整机 EFI 与文档仓库**：[`yuanshuai2017/H3C-MegaBook-Hackintosh`](https://github.com/yuanshuai2017/H3C-MegaBook-Hackintosh)

---

## 1. 目标硬件拓扑

基于 Linux 原厂 HDA Codec Dump 实测确认：

- **音频控制器**：Intel Lunar Lake-M HD Audio / ACE DSP（PCI `00:1f.3`，`PciRoot(0x0)/Pci(0x1F,0x3)`，`8086:a828`，Subsys `193d:5001`，出厂 PCI Class Code `040100`）
- **音频编解码器（Codec）**：Realtek **ALC897**（`0x10ec0897`，Rev `0x100402`，标准 HD Audio 总线，非 SoundWire）
- **物理接口分布**（本机**无** 3.5mm 耳机孔）：

| 功能 | Node ID | 原厂 Pin Default | 信号路径 | 说明 |
| :--- | :---: | :---: | :--- | :--- |
| **主扬声器** | `0x14` (20) | `0x90170110` | `0x14 ← 0x0c ← 0x02` | 带外置功放使能 `EAPD`（`0x01470c02`） |
| **低音扬声器** | `0x15` (21) | `0x90170112` | `0x15 ← 0x0d ← 0x03` | 四扬声器（2+2）对称配置 |
| **内置麦克风** | `0x12` (18) | `0x90a60120` | `0x07 ← 0x12` | 直连 ALC897（非 Intel DMIC），原生可用 |
| 其余所有引脚 | `0x16`–`0x1f` | `0x411111f0` | 未连接 | 全部屏蔽，防止悬空 `0x1b` 误报耳机插入导致扬声器静音 |

---

## 2. 本分支相对上游的 5 项核心改动

按提交顺序（`master..h3c-megabook14-lnl`）：

1. **`ec7bec7` — 原生支持 Intel Lunar Lake-M (`0xA828`) HDA 控制器**
   - 在 `Resources/Controllers.plist` 加入 `0xA828`（`43048`），将 `AppleHDAController` 的 `configRead16(2)` 映射至 `0x9D70`，无需在 `DeviceProperties` 中仿冒 `device-id`。
2. **`1e7f728` — 新增 ALC897 Layout `24` / `25`（四扬声器 + 内置麦 + `IdleTimeout = 0`）**
   - **`layout 25`**：使用苹果原生内核 `SoftwareDSP`（`DspVolume` → `Dsp2To4Splitter` → `Dsp2To4Splitter` → `Dsp4ChOutput`），系统侧呈现为标准的 2 声道「内建扬声器」，底层自动分发至 `Node 0x02`（主扬声器 Ch 1/2）与 `Node 0x03`（低音扬声器 Ch 3/4），4 颗扬声器同步工作且原生音量键有效。
   - **`layout 24`**：纯单 DAC（`0x14` 主扬声器 + `0x12` 内置麦）2 声道保底布局。
   - 两个布局均内置 **`IdleTimeout = 0`**（对齐 Windows 原厂 `oem11.inf` `ConservationIdleTime=0 / PerformanceIdleTime=0`），亮屏待机时跳过 30 秒空闲掉 `D3`，彻底消除日常播放/系统提示音开头的唤醒爆音，同时整机睡眠仍正常掉电。
3. **`82fcf4e` — 新增 ALC897 Layout `26`（默认推荐：内置 H3C 原厂 Windows APO 10 段内核 EQ）**
   - 在 Windows 下通过 REW Stereo Mix 纯数字环回实测提取 H3C 原厂 APO（`h3cbookapo.dll` + `libTVSDXAudioFilter.dll`）传递函数（左右声道平均差异 `0.04 dB`），将拟合得到的 10 段参量均衡（1×二阶高通 `188.92 Hz` + 9×Peaking EQ，`50 Hz–18 kHz` 拟合误差 `RMSE = 0.185 dB`）直接写进苹果原生内核 `DspEqualization32`，串联 `-8.0 dB` `DspGainStage` 防削波与 `DspSplineLimiter`。
   - 无需任何第三方后台 EQ 软件（零虚拟声卡延迟、零常驻进程），开箱即得贴近 Windows 原厂的四扬声器调音。
4. **`5e39462` — H3C (`0x193D5001`) 硬件防爆音 EAPD 上下电时序**（`AppleALC/kern_alc.cpp` + `PinConfigs`）
   - 仅精准匹配 `IOHDACodecFunctionSubsystemID == 0x193D5001`，不影响其他机型：
     - **开机阶段**：`ConfigData` 末尾保持 `0x14/0x15` 静音且 `EAPD` 关闭（`0143b080 0153b080 01470c00`），消除跑码加载驱动时的爆音；
     - **进睡眠 / 关机前**：在 `performPowerChange(..., to = Sleep)` 掉 `D3` 之前，先保存用户当前 `0x14/0x15` 静音状态（`alc-saved-amp14/15`）→ 静音 `0x14/0x15` → 延时 15ms → 关闭 `EAPD (01470c00)` → 延时 40ms，消除进睡眠爆音；
     - **开机 / 唤醒恢复时**（`Idle` 或 `Active` 均触发）：保持 `EAPD` 关闭完成 `D3 → D0` 直流偏置充电 → 延时 120ms 充稳 → 静音下打开 `EAPD (01470c02)` → 延时 40ms 功放软启动 → 按睡眠前保存的状态精准还原 `0x14/0x15`（冷启动默认解除静音），彻底避免唤醒仅触发 `0 → 1 (Idle)` 时功放保持关闭的问题。稳态运行后零延时透传。
5. **`0a192b2` — `S0ixStandby -s0ixd3` 慢开机 `D3hot → D0` 自动救援**（`AppleALC/kern_alc.cpp`）
   - 当开机超过 60 秒时，`S0ixStandby` 的 `-s0ixd3` 可能在 `SimpleHDA` 加载 `AppleHDAController` 之前将 `00:1f.3` 提前置入 PCI `D3hot`，导致 `AppleHDAController` 读出 `GCTL = 0xFFFF` 并退出。
   - 在 `AppleHDAController::start()` 钩子执行前自动检测 PCI `PMCSR`（`0x54`）：若处于非 `D0` 则拉回 `D0`（延时 15ms、恢复 PCI `Command` Memory/BusMaster 并补清 `TCSEL = TC0`），在不关闭 `-s0ixd3` 的前提下彻底避免偶发音频消失。

---

## 3. Layout 对比与选择

| `layout-id` | Hex（`Data`） | 特性 | 适用场景 |
| :---: | :---: | :--- | :--- |
| **`26`** | `1a000000` | 四扬声器 + 内置麦 + `IdleTimeout=0` + **H3C 原厂 APO 内核 EQ** | **默认推荐**（免第三方 EQ 软件） |
| **`25`** | `19000000` | 四扬声器 + 内置麦 + `IdleTimeout=0`（平直无 EQ） | 配合 eqMac 等软件自调 EQ |
| **`24`** | `18000000` | 单主扬声器 `0x14` + 内置麦 + `IdleTimeout=0` | 2 声道极简保底 |

---

## 4. macOS 26 Tahoe 部署与 OpenCore 配置

macOS 26 Tahoe 移除了系统内建的 `AppleHDA.kext`，需配合 [`laobamac/SimpleHDA`](https://github.com/laobamac/SimpleHDA) 使用（免破系统卷）：

1. **OpenCore `Kernel -> Add` 加载顺序（必须严格按顺序）**：
   1. `Lilu.kext`
   2. `AppleALC.kext`（本分支编译版）
   3. `SimpleHDA.kext`（`MinKernel = 25.0.0`；`SimpleHDA 1.0.3+` 检测到外置 `AppleALC.kext` 时会自动跳过内置 ALC 并由本分支接管）
2. **OpenCore `Kernel -> Quirks`**：
   - `DisableLinkeditJettison = true`
3. **安装 HAL 插件**（推荐）：
   - 安装 `SimpleHDA-HAL-*.pkg` 至 `/Library/Audio/Plug-Ins/SimpleHDA/AppleHDAHALPlugIn.bundle`。
4. **OpenCore `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x1F,0x3)`**：

| Key | Type | Value (Hex) | 说明 |
| :--- | :--- | :--- | :--- |
| `class-code` | `Data` | `00030400` | 将出厂 `040100`（Intel SST/DSP）伪装为标准 HDA `040300` |
| `layout-id` | `Data` | `1a000000` | `26`（默认原厂 EQ）；切换平直改 `19000000`（`25`） |
| `alctcsel` | `Data` | `01000000` | 清零 PCI `0x44`（`TCSEL = TC0`）启用 DMA snoop，根治 Lunar Lake 播放卡顿 |
| `AFGLowPowerState` | `Data` | `01000000` | 配合 `IdleTimeout=0` 保活且绕开 `AFG=0` 开机无声坑（**切勿设为 `00000000`**） |

---

## 5. 分支说明

- **`h3c-megabook14-lnl`（本分支）**：完整功能自用分支，包含 Lunar Lake `0xA828`、Layout `24/25/26`（含原厂 APO 内核 EQ）、`0x193D5001` 防爆音 EAPD 时序与 `-s0ixd3` 慢开机救援。
- **`pr/h3c-megabook14-lnl`**：精简上游 PR 分支，仅包含上游接受度最高的 `0xA828` 控制器支持与纯净无 EQ 四扬声器 Layout `24`，已提交至 `acidanthera/AppleALC`。

---

## 6. 致谢

- [Acidanthera](https://github.com/acidanthera/AppleALC) — AppleALC、Lilu、MacKernelSDK
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) — macOS 26 Tahoe 免破系统卷 `AppleHDA` 内存恢复方案
