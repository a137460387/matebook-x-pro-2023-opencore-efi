# 睡眠 / 唤醒诊断与结论（MateBook X Pro 2023）

> **结论：睡眠不可用，保持禁用（`SleepDisabled=1`）。** S3 待机可正常进入，但**从 S3 唤醒时死在固件阶段**——`Failure during sleep: 0x0000001F : EFI/Bootrom Failure after last point of entry to sleep`，两次复现，只能强制关机。`hibernatemode 0`（纯 S3）同样失败；`hibernatemode 25`（S4 断电休眠）唤醒后变成全新开机、内存镜像未还原。华为固件 S3 恢复缺陷，macOS 运行时/ACPI 侧无解。
>
> 取证日期 2026-12-08，macOS Sequoia 15.8.3。传统 S3 路径已确认（全 ioreg 无 `LowPowerS0Idle`/`ModernStandby`/`S0ix` 能力键）。

## 1. 初始状态（修复前）

`SleepDisabled` 由 `pmset disablesleep 1` 写入 `/Library/Preferences/com.apple.PowerManagement.plist`（`SystemPowerSettings.SleepDisabled = true`），**不是 OC config 或 NVRAM 写死的**——config 全文无 `sleep` 字样，boot-args 与 NVRAM 均无 sleep 变量。

```
$ pmset -g | grep -iE "SleepDisabled|sleep"
 SleepDisabled		1
 disksleep            0
 sleep                1 (sleep prevented by ZCode)
 displaysleep         20
```

## 2. 测试过程与证据

### 2.1 第一次（默认配置，hibernatemode 3，合盖）

```
2026-12-08 08:40:28 Sleep    Entering Sleep state due to 'Clamshell Sleep' (Batt 76%)
2026-12-08 08:51:41 Failure  Failure during sleep: 0x0000001F : EFI/Bootrom Failure after last point of entry to sleep
```

合盖唤不醒，黑屏卡死，强制关机。

### 2.2 第二次（纯 S3：hibernatemode 0、standby 0、autopoweroff 0）

```
2026-12-08 09:02:45 Sleep    Entering Sleep state due to 'Idle Sleep' (Batt 67%)
2026-12-08 09:04:32 Failure  Failure during sleep: 0x0000001F : EFI/Bootrom Failure after last point of entry to sleep
```

仍是同一失败码 → **排除休眠镜像（hibernatemode 3 的 sleepimage 还原）为主因**。

### 2.3 第三次（拔 USB 有线网卡 + 关 womp/acwake/ttyskeepawake）

```
2026-12-08 09:12:34 Sleep    Entering Sleep state due to 'Clamshell Sleep' (Batt 60%)
2026-12-08 09:12:35 Wake Requests  [mDNSResponder ...] [UserWake wakeAt=09:16:17]
（无 Wake，无 Failure 行；09:26:28 手动重启，SMC shutdown cause: 5）
```

仍无法从 S3 恢复 → **排除 USB 有线网卡、网络唤醒（womp）、电源切换唤醒（acwake）为主因**。

### 2.4 第四次（hibernatemode 25，S4 断电休眠）

```
hibernatemode 25 生效。执行 pmset sleepnow 后机器像关机一样断电。
按电源键开机 → 经过 OC 界面/进度条 → 变成全新开机（程序未保留，sleepimage 未还原）。
```

→ **S4 也不可用**：内存镜像未恢复，退化为冷启动。

## 3. 已排除的原因

| 候选 | 排除依据 |
|---|---|
| 休眠镜像还原（hibernatemode 3） | hibernatemode 0 仍 `0x1F` |
| USB 有线网卡唤醒链路 | 拔掉网卡后仍无法唤醒 |
| 网络/电源切换唤醒源 | womp=0、acwake=0 后仍失败 |
| `SSDT-RTCAWAC` 配置错误 | RTC(PNP0B00) 正常枚举、无 AWAC(ACPI000E) 残留，78 字节标准最小实现 |
| `DisableRtcChecksum` | 为 false（RTC 可写），非嫌疑点 |
| 休眠镜像文件系统 | S4 场景下镜像未还原，非读写失败 |

## 4. 残余嫌疑（均在固件侧，运行时改不动）

- **USB 键盘/触控/Hub 的 `_PRW` 唤醒源**：指向 GPE 0x69 / 0x6D（`acpi-wake-gpe = 105 / 109`）
- **DSDT `_WAK` / `_PTS` 返回链路**：S3 唤醒后固件执行恢复代码失败
- 更高阶手段（dump DSDT 改 `_WAK`、SSDT 裁掉 USB wake 能力）**成功率低且改错会导致开不了机**，收益/风险不划算，未执行

## 5. 当前状态与替代方案

保持禁用：

```bash
sudo pmset -a disablesleep 1
sudo pmset -a sleep 0
sudo pmset -a hibernatemode 3
sudo pmset -a displaysleep 20
```

- **合盖 = 关屏，不睡**。日常使用够用（非睡眠场景）。
- 需长时间离开：手动关机。
- 若将来要再试：先只读 dump DSDT 的 `_PTS`/`_WAK`/`_PRW`，评估后再动，且必须有 U350 恢复盘兜底。

## 6. 关联记录

- 空闲功耗优化（XCPM C-state patch、VoodooI2C polling 根因）见 [xcpm-cstate-diagnosis.md](xcpm-cstate-diagnosis.md)
- 睡眠唤醒失败与 `WhateverXeForceWakeIRQProtected` 等驱动侧标志无直接因果证据（仅观测到存在），未作为结论
