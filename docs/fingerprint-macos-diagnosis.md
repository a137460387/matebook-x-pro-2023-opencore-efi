# macOS 指纹解锁 / Apple Watch 自动解锁 可行性诊断

> 结论先行：**图形界面刷指纹进系统（登录窗口 / 锁屏 / 装软件授权弹窗）在本机不可能**——缺 Secure Enclave，属硬件缺失，非驱动或权限问题。**Apple Watch 自动解锁实测不可用**——断点在「BLE 连手表超时 + AWDL 安全测距未启动」（驱动级，非 SMBIOS 可修）。唯一尚未判死但很硬的方向是「终端 `sudo` 指纹」，前提是先在 macOS 下驱动起 Goodix SPI 控制器，而该控制器当前 MMIO 不响应。
>
> 本文所有判定均附实测证据（命令输出 / 系统日志），推断与待验证项单独标注。取证日期 2026-12-07，系统 macOS Sequoia 15.8.3。
>
> **勘误（同日）**：初版曾判定「Intel 网卡无 AWDL，AirDrop 预计也不可用」。该判定已被实机证伪——本机**隔空投送双向传文件成功**，AWDL 数据链路正常工作。自动解锁的真实断点见第 5 节（BLE 连接超时 + AWDL 安全测距未起），与「AWDL 完全不可用」不是一回事。

## 0. 结论速览

| 目标形态 | 状态 | 根因 | 可修复性 |
|---|---|---|---|
| 登录 / 锁屏刷指纹（Touch ID 本义） | ❌ 不可能 | 无 Secure Enclave，信任根不存在 | 无（缺硬件） |
| 装软件 / 装服务授权弹窗刷指纹 | ❌ 不可能 | SecurityAgent/authd 硬绑 Secure Enclave，受 SIP 保护，不开放第三方 | 无（缺硬件） |
| 终端 `sudo` 指纹验证 | ⚠️ 理论可行、未达成 | PAM 栈可插自写模块，但需先驱动 SPI 指纹；且多半只能终端内按指纹，做不出原生弹窗 | 高难度开发 |
| Apple Watch 自动解锁 | ❌ 不可用 | BLE 连手表 10s 超时 + AWDL 安全测距未启动（`awdlBringUpTime=0`/`awdlRangingTime=0`）；AWDL 本身可传数据（AirDrop 正常），差在自动解锁特有的持续 BLE 连接与安全测距支持 | 低（驱动级；重配对手表可试但低概率） |
| 雷电外置博通卡补 AWDL | ❌ 当前不成立 | macOS 未加载雷电驱动，无 PCIe 隧道 | 极低 |

Linux 对照：**libfprint GDIX51C0 驱动已验证可用**（录入 + verify-match 成功），同一颗硬件在 Linux 下工作正常，证明问题仅在 macOS 侧。

## 1. 指纹硬件与 SPI 控制器

- 传感器：Goodix **GDIX51C0**，电源键集成，SPI 连接，TLS-PSK 协议 + Chicago 主机侧匹配算法。
- SPI 控制器：Intel LPSS **8086:51aa**（Raptor Lake-P），ACPI 名 `SPI0`，`acpi-path = IOACPIPlane:/_SB/PC00/SPI0@1e0002`。
- `ioreg` 实测：BAR0 物理地址 `0x40111d4000`，length `0x1000`；`IOInterruptSpecifiers` 已分配；PCI 资源正常。

### 1.1 MMIO 不响应（核心障碍）

多轮 `GoodixSPIProbe.kext` 只读/半写探测结果：

- 切 D0（PMCSR `0x000b → 0x0008`）成功、开 Memory Space Enable（command `0x0004 → 0x0006`）成功。
- **但 BAR0 全区间（0x000–0xf00）MMIO 读回全部 `0xffffffff`**，SSCR0/SSCR1/SSSR/CAPS 同样全 1。
- 一次 Memory Enable 关闭状态下偶现 `BAR0[0x400]=0x00000003`，开启 Memory Enable 后不复现 → 判定为无效读数，非设备活动证据。

**推断（未验证）**：LPSS 控制器处于时钟门控 + 复位状态时整片 BAR 读全 1 属正常现象。要确证设备能否唤醒，必须**首次写 LPSS private register**（BAR0+0x204 解复位、BAR0+0x200 解时钟门控）后回读——此步尚未执行（需从只读转为写硬件寄存器）。

### 1.2 Apple 原生驱动不匹配本芯片

- 系统存在 `AppleIntelLpssSpiController.kext` 与 `AppleIntelLpssGspi.kext`，但均未加载。
- `AppleIntelLpssGspi` 匹配条件：`IOPCIMatch = 0x80208086&0xc230ffff`。
- 代入本芯片：`0x51aa & 0xc230 = 0x4020 ≠ 0x8020` → **不匹配**。Apple 从未出过 Raptor Lake 的 Mac，匹配表自然不含此 ID。`IOPCIMatch` 读真实 PCI config，DeviceProperties 改不了 device-id，难以伪装。
- 现状另一干扰：自写 `GoodixSPIProbe`（`IOProbeScore=1000`）占住该 PCI function 的匹配位。

**结论**：macOS 侧没有任何驱动对该 LPSS SPI 做 bring-up。借 Apple 原生驱动接管这条最省力的路已堵死；仅剩「自写 kext 做 bring-up」，且第一步（写 private register 唤醒）尚未验证成败。

## 2. 为什么登录 / 锁屏指纹不可能

- macOS 登录窗口（loginwindow）、锁屏的生物识别走 Apple 私有通道，指纹比对与放行决定都在 **Secure Enclave**（独立安全芯片）内完成，主系统只收「过 / 不过」结果。
- 黑苹果机器**物理上没有这颗芯片**，软件无法冒充硬件信任根。
- 这是架构事实，与「破解 / 越狱 / 关 SIP」无关——黑苹果本就长期处于 SIP 关闭 + 签名放宽状态，依然造不出 Secure Enclave。

## 3. 为什么「装软件 / 装服务」授权弹窗指纹不可能

- 该弹窗由 **Authorization Services / SecurityAgent**（后端 `authd`）弹出，与终端 `sudo` 的 PAM 栈**不是同一套验证栈**。
- 其「用指纹代替密码」能力由 Apple 写死在系统安全组件内，仅在**具备 Touch ID 硬件**的 Mac 上才出现指纹入口；本机无 Secure Enclave，弹窗根本不提供指纹选项，只能输密码。
- SecurityAgent 受 SIP 保护，不开放第三方插件，自写指纹驱动无合法接口接入。

**这是本机最封闭、最依赖缺失芯片的一环，第三方指纹无法插入。**

## 4. 终端 `sudo` 指纹（唯一尚存方向）

- macOS `/etc/pam.d/sudo` 走 PAM 栈，可插入自写 PAM module，在其中调用自写 Goodix 用户态驱动做匹配，替代输密码。
- 这是 Linux 之外 macOS 唯一能落地的「指纹解锁」形态，**上限为命令行 `sudo` / `su`，进不了图形桌面**。
- Apple 原生的 `pam_tid.so` 会弹出带指纹图标的系统授权窗，但它背后同样对接 Secure Enclave，本机用不了；自写 PAM module **能否驱动出同样的原生弹窗未验证**，大概率只能做到「终端内按指纹」而非系统弹窗。

**三座山**：① 写 LPSS 寄存器唤醒 SPI 控制器（未验证能否成功）；② 从零写 macOS Goodix 驱动（TLS-PSK + Chicago 匹配，工作量巨大）；③ 写 PAM module 接上。最底层第一座目前就未翻过。

## 5. Apple Watch 自动解锁实测

系统能力层就绪，但实际解锁撞墙。

### 5.1 就绪证据
- `ifconfig awdl0`：接口存在，`flags=UP,BROADCAST,RUNNING`（`status: inactive` 为常态，仅会话期 active）。
- `SPAirPortDataType`：`AirDrop: Supported`、`Auto Unlock: Supported`。
- `rapportd`（用户 + 系统实例）、`sharingd` 均在运行；系统设置内「用 Apple Watch 解锁」开关可打开并配对成功。
- 手表侧正常：日志 `AcLv Watch (10) → User (11)`，RSSI −44，戴上且已解锁、就在近旁。

### 5.2 失败证据链（锁屏→唤醒实测）

两次干净复现（17:28 与 18:11~18:13），结论一致。

- 解锁确实发起：loginwindow `AutoUnlock state:3 - Active, '正在使用Apple Watch解锁…'`，界面转圈可见（约 9 秒；键鼠唤醒时该态仅 ~3ms 肉眼不可见）。
- 手表状态排除项：曾出现「必须解锁 Apple Watch 才能用它来解锁此 Mac」——把手表解锁到贴腕状态后，提示即消失并进入转圈，说明手表侧无问题。
- 决定性错误（18:11 与 18:13 两轮完全相同）：
  - `sharingd … didConnectToPeer … WPErrorDomain Code=7 "The connection to peer … didn't complete in 10.00 seconds"` ← **BLE 连手表 10 秒超时**
  - `sharingd … Error sending AWDL info … NSOSStatusErrorDomain Code=-6723`
  - `sharingd … SFAutoUnlockErrorDomain Code=103 "AWDL info exchange failed"`（附 Code=135）
  - Metric `com.apple.sharing.AutoUnlock.Attempt`：`awdlBringUpTime=0, awdlRangingTime=0, bleAWDLInfoXTime=0, withinRange=false, success=0, errorCode=157/135, cancelTime≈14956~14983ms`（deviceModel `Watch6,2`, watchOS `26.6.1`）。
- **本轮干净复现中未再出现** `IDS device not cloud paired` / `ltkInfo` 错误——说明失败发生在更早的连接环节，而非云端配对。

### 5.3 根因（已按实测修正）

1. **主因：自动解锁特有的 BLE 连接 + AWDL 安全测距未建立（驱动级）**。隔空投送只需 AWDL 传数据，实测双向可用，证明 **AWDL 数据链路是通的**。但自动解锁额外要求「Mac 与手表建立持续 BLE 连接（`didConnectToPeer`）+ AWDL 安全测距（`awdlRangingTime`/`withinRange`）」——本机这一步 10 秒超时、测距计时全 0，随后整轮被取消。这是 Intel AX211 + AirportItlwm 在 Continuity 最深层能力上的缺失，**非 config / SMBIOS 可修**。
2. **次要（本轮未复现）：SMBIOS 身份不全**。实测 Serial = REPLACE_ME、MLB = REPLACE_ME（ROM 有效 6 字节、board-id `Mac-5F9802EFE386AA28` = MacBookPro16,2）。首轮曾见 `IDS device not cloud paired`，但干净复现（转圈完整）未再出现，故**不是当前主因**；即便补全也解决不了第 1 条。

### 5.4 唯一低成本可试项（低概率）

在「手表 App / 系统蓝牙」中移除手表后重新配对，清掉可能的陈旧 BLE bond。若 `didConnectToPeer` 超时由陈旧配对记录导致，此举或有改善；但 AWDL 安全测距这层若驱动不支持，仍然失败。**不保证有效**。

## 6. 雷电外置博通卡补 AWDL（不成立）

设想用雷电外置 PCIe 扩展坞接原生博通卡补上 AWDL。实测否决：

- `system_profiler SPThunderboltDataType` → **`Thunderbolt/USB4: No drivers are loaded.`**
- `SPUSBDataType` 仅见 `AppleUSBXHCIPCI` / `AppleUSBXHCISPT`，**无 `AppleThunderboltNHI`**（PCIe 隧道核心栈未起）。
- 硬件确有 TBT4 能力（i7-1360P；`UsbHostControllerUSB4LPMPolicy=1`），但 macOS 未加载雷电驱动 → **无 PCIe 隧道** → 外置 PCIe 博通卡无法被枚举为网卡。

**待验证**：黑苹果强行驱动雷电 PCIe 隧道（特定 ACPI SSDT + 被 macOS 认可的雷电控制器）难度极高，且即便通了还叠加外置 WiFi 卡热插拔枚举失败、SMBIOS 身份墙等多重不确定，实际可行性极低。

另注：机内无线位为 **CNVi 接口**（Intel 专用），与博通 PCIe 卡物理不兼容，无法内部换卡。

## 7. 现状与唯一可继续方向

- **免密解锁图形桌面：三条路全部以证据关闭**（指纹无 Secure Enclave、Auto Unlock 卡在 BLE 连接超时 + AWDL 安全测距未启动、外置博通无雷电隧道）。
- **唯一尚存**：密码登录 + （若 SPI 控制器能唤醒）终端 `sudo` 指纹。
- 继续 SPI 线的下一步（决定性实验，需从只读转为写硬件）：自写 kext 首次写 BAR0+0x204 解复位、BAR0+0x200 解时钟门控，回读 MMIO 判断控制器能否活。此为「命令行指纹」的唯一入口，也是目前唯一未彻底判死但很硬的方向。

## 8. 安全与操作约束（留档）
- 密码不得进入聊天、命令、脚本或环境变量（可能落日志）。
- 硬件寄存器写、EFI 变更由 macOS 侧 ZCode 执行；重启由人工完成。
- 诊断阶段全程只读；转写阶段前先人工备份。
