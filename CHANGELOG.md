# Changelog

## docs: 睡眠/唤醒诊断（S3 固件缺陷，睡眠关闭）(2026-12-08)
- 新增 [docs/sleep-s3-diagnosis.md](docs/sleep-s3-diagnosis.md)，纯文档、无 EFI 改动
- **结论：睡眠不可用，保持 `SleepDisabled=1`**。S3 能进入，但唤醒死在固件阶段 `0x0000001F : EFI/Bootrom Failure after last point of entry to sleep`，两次复现只能强制关机
- **排除法**（均实测）：休眠镜像（`hibernatemode 0` 仍 `0x1F`）、USB 有线网卡（拔掉仍失败）、网络/电源唤醒源（`womp=0 acwake=0` 仍失败）、`SSDT-RTCAWAC`（RTC 正常枚举无 AWAC 残留）
- **S4 替代也失败**：`hibernatemode 25` 断电休眠唤醒后变全新开机、`sleepimage` 未还原
- 残余嫌疑（USB `_PRW` GPE 0x69/0x6D、DSDT `_WAK`/`_PTS`）均在固件侧，运行时/ACPI 改不动，高阶 DSDT 改法成功率低且风险高，未执行
- README 功能状态表「睡眠」由「未充分验证」改为「不可用」+ 已知限制新增睡眠条目

## docs: 雷电 / USB4 口能力诊断 (2026-12-08)
- 新增 [docs/thunderbolt-usb4-diagnosis.md](docs/thunderbolt-usb4-diagnosis.md)，纯文档、无 EFI 改动
- **结论：未定论，缺真雷电设备验证**。已确认：BIOS 雷电开关打开、`TRP0`/`TRP2` 根口存在且 ACPI `_STA=15`、支持热插拔；但 ACPI/PCI 层**无 NHI 节点**、`AppleThunderboltNHI` 不加载、根口 `LinkStatus=0x1001`（width=0）
- **关键排除**：测试用的 ACASIS TBU405Pro "USB4/雷电兼容" NVMe 盒实为 **Realtek RTL9210 纯 USB 桥**（`Protocol: USB`、`VID 0bda PID 9210`、UAS/SCSI、5Gb/s、挂 PCH xHCI `SS02`），物理上无雷电隧道能力，**不能用于验证雷电**。此结论修正了此前"雷电不可用"的过早判断
- 后续需真雷电设备（Intel JHL 桥）复测；若仍无 NHI/width=0，则判定固件不暴露雷电隧道（软件层无解）
- 同步修正 [docs/fingerprint-macos-diagnosis.md](docs/fingerprint-macos-diagnosis.md) 第 6 节措辞（雷电外置博通方案不可行的理由改为"即便雷电通也叠加多重墙"，而非断言雷电不可用）；README 已知限制新增雷电条目

## v2.14.2 (2026-12-08)
- **修复 OpenCore 界面不插盘黑屏**：日常（不插 USB 盘）开机只有进度条、无 OC 选择界面；插 U350/外接盘时界面清晰正常
- **根因**：华为固件引导内置盘时不初始化 UEFI GOP → OC 图形(OpenCanopy)和文本(BuiltinText)界面都画不出，仅黑屏；但引导逻辑正常（空格可截停 picker、超时自动进默认项）。插 USB 盘启动触发固件完整初始化故能显示。证实非 config 问题：同一 `OpenCore.efi`/`BOOTx64.efi`（sha256 一致）+ 同一显示配置，插盘清晰、不插盘黑屏，唯一变量是固件引导路径
- **改动（efi-sequoia）**：`UEFI→Output→DirectGopRendering` = `false → true`（OC 直接接管画屏，不依赖固件 GOP）。单此一项即修复，分辨率保持 `Max`、`PickerMode=External`、`TextRenderer=BuiltinGraphics` 均不变
- **排错留档**：先后试过 PickerMode(External→Builtin)、TextRenderer(→BuiltinText)、Resolution(Max→1920x1080)、ForceResolution、ClearScreenOnModeSwitch 均无效——均非根因；`DirectGopRendering=true` 是唯一有效项。华为 BIOS 无 Fast Boot 类开关，固件侧无法关
- 已实机验证（2026-12-08，不插盘重启）：OC 界面以原生 Max 分辨率清晰显示，可正常选启动项
- **U350/1401 救援盘已同步**：其 OC config 同样设为 `DirectGopRendering=true`（备份 `config.plist.bak-v2142`），其余设置（boot-args/Target=67 等旧配置）保持原样未动。该盘原本插盘启动即可正常显示，同步仅为配置统一
- **回滚**：`DirectGopRendering` 改回 `false` 即恢复旧行为
- efi-tahoe 未改动（未实机验证）

## docs: 指纹 / Apple Watch 自动解锁诊断 (2026-12-07)
- 新增 [docs/fingerprint-macos-diagnosis.md](docs/fingerprint-macos-diagnosis.md)：macOS 指纹解锁与 Apple Watch 自动解锁可行性全链路诊断，纯文档、无 EFI 改动
- **三条免密解锁图形桌面的路均以实测证据关闭**：① 登录/锁屏/装软件授权弹窗刷指纹不可能（无 Secure Enclave，硬件缺失，与越狱/关 SIP 无关）；② Apple Watch 自动解锁不可用（转圈可见但约 9s 后回退密码框，断点为 `didConnectToPeer` BLE 连手表 10s 超时 + `awdlBringUpTime=0`/`awdlRangingTime=0` 安全测距未启动，`SFAutoUnlockErrorDomain Code=103`）；③ 雷电外置博通卡补 AWDL 不成立（`Thunderbolt/USB4: No drivers are loaded.`、无 `AppleThunderboltNHI`、无 PCIe 隧道）
- **勘误**：初版曾判定「Intel 网卡无 AWDL、AirDrop 预计不可用」，已被实机证伪——本机隔空投送双向传文件成功，AWDL 数据链路正常。自动解锁的断点在「自动解锁特有的持续 BLE 连接 + AWDL 安全测距」，与「AWDL 完全不可用」不是一回事。文档已按实测修正并加勘误标注
- **唯一尚存但未达成方向**：终端 `sudo` 指纹（PAM 可插自写 module），前提是先驱动 Goodix SPI 控制器（8086:51aa）；该控制器 macOS 下 BAR0 MMIO 全读 `0xffffffff`，Apple 原生 `AppleIntelLpssGspi`（`IOPCIMatch 0x80208086&0xc230ffff`）不匹配本芯片（`0x51aa & 0xc230 = 0x4020 ≠ 0x8020`），下一步决定性实验需从只读转为写 LPSS private register（BAR0+0x200/0x204）唤醒
- **Linux 对照**：同一颗 Goodix GDIX51C0 在 Linux libfprint 下已验证可用（录入 + verify-match），证明障碍仅在 macOS 侧
- 附带：README「已知限制」新增指纹条目

## v2.14.1 (2026-12-04)
- **触屏回退 per-controller polling**：v2.14.0 的中断模式触屏实机体验**不可用**——窗口无法拖动、点击变长按、多点触控失效。1MHz I2C 提速实验无改善，确认瓶颈为中断链路结构性延迟（非总线速度）
- **改动（两套 EFI 同步）**：`DeviceProperties → Add` 新增 `PciRoot(0x0)/Pci(0x15,0x1)` → `force-polling` = DATA `01000000`（仅触屏所在 I2C1 控制器强制 polling）。触控板 I2C0 保持中断模式不受影响
- **最终形态**：触控板 = 中断模式（无功耗代价）；触屏 = per-controller polling（流畅，轮询线程常驻）。全局 `-vi2c-force-polling` 维持删除状态
- **功耗影响**：触屏轮询线程常驻 Core 0 → 封装深睡再次被顶 → 整机回到约 11.8W 档。v2.14.0 的省电收益（Core 0 深睡 48~59%、封装 C6 4.5~5.5%）仅在**不用触屏**时可获得：删该 DeviceProperty 即切回中断模式，或删 SSDT-TPL1 注入彻底禁用触屏。三模式切换成本 = 单条配置改动 + 重启
- SSDT-TPL1 维持 pin 0x0151 修正版（polling 模式下 pin 不参与，但修正值保留以免未来回归）
- **回滚**：删除 `PciRoot(0x0)/Pci(0x15,0x1)` 条目即回到 v2.14.0 中断模式
- **已实机验证通过**（2026-12-04，重启后）：触控板中断模式正常（移动/滚动/缩放/点击/手势），触屏恢复到改造前 polling 的流畅度（拖窗口跟手、连续点击无丢失、无误判长按、多点触控恢复）
- 完整决策链见 [docs/xcpm-cstate-diagnosis.md](docs/xcpm-cstate-diagnosis.md) 第 16 节

## v2.14.0 (2026-12-04)
- **触控板/触屏全面切换到中断模式（VoodooI2C polling → interrupt），修复 Core 0 常驻活跃与约 4W 功耗差距**。已实机验证：触控板正常、触屏正常、Core 0 驻留从 0.5% 升至 48.7~59.1%、封装 C-state 从全 0 升至 28.6~30.9%（首次稳定出现 C6 4.5~5.5%）
- **根因链**：手写 `SSDT-TPL1` 的 `GpioInt` pin `0x00F1`（241）与原厂 DSDT `GNUM(0x090E0011)` 计算结果 `0x0151`（337，`GPCL[14][8]=0x0140 + 0x11`）不符 → VoodooI2C 中断注册错误引脚 → 触屏中断无数据 → 全局 `-vi2c-force-polling` 被迫启用 → 内核线程常驻 Core 0 → 封装深睡被顶 → 整机多耗约 4W（Linux 对照 7.69W vs macOS 11.79W）
- **改动（两套 EFI 同步）**：① `SSDT-TPL1.aml` 两处 `GpioInt` pin `0x00F1 → 0x0151`（iasl 重编译，456 字节，与原版差 8 字节）；② `boot-args` 删除 `-vi2c-force-polling`。efi-tahoe 的 SSDT 修正同步但**未实机验证**
- 实机验证过程：先全局去 polling（触控板正常、触屏失效）→ 确认触屏 I2C1 与触控板 I2C0 是不同控制器 → 对照 Linux 的 I2C 控制器 APIC 中断与 Windows 原厂 IRQ 分配（触控板 1024/触屏 1025）→ dump 原厂 DSDT，还原 `GNUM`/`INUM`/`GPC1`/`GPCL` 公式链 → 算出正确 pin `0x0151` → 重编译替换 → 触屏中断模式正常工作
- **已知权衡**：中断模式下触屏点击/滑动灵敏度不如原 polling 流畅（中断链路延迟 vs 轮询即时读取）。可选后续优化：触屏 I2C 速度 400kHz→1MHz（`SPED` 字段），未验证
- **证据留档**：`docs/experiments/SSDT-TPL1-pin0151.dsl`（修正源码）、`SSDT-TPL1-pin0151.aml`（编译产物）、`README.md`（原理与验证方法）；诊断文档新增第 14、15 节
- **回滚**：`boot-args` 加回 `-vi2c-force-polling` + 用 `EFI/OC/ACPI/SSDT-TPL1.aml.bak` 恢复原版 SSDT，即可回到 polling 旧行为
- 诊断文档第 14 节已记录 VoodooI2C polling 是 Core 0 不睡的根因（commit `05c19a7`），第 15 节记录 pin 修正过程与最终数据

## v2.13.1 (2026-12-03)
- **boot-args 调整（仅 efi-sequoia）**：去掉 `-v`，新增 `-nvmefaspm`。新值：`debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt ctrsmt=full -vi2c-force-polling -nvmefaspm`
- 原因：NVMeFix 1.1.4 在本机存在**间歇性初始化失败**，四次对照启动中带 `-v` 的两次均失败（无 `apst`/`quirks` 属性），不带 `-v` 的两次均成功（DEBUG 与 RELEASE 各一次）。**相关不等于因果，已如实记录**；RELEASE 与 DEBUG 都能正常工作，无需长期保留 DEBUG。排障时可临时加回 `-v`，接受该次启动 NVMeFix 可能失效
- `-nvmefaspm` 实测无副作用：日志 `ASPM transition on PEGP from 42 to 42`，`0x42` bit1 = L1 Entry Enabled，链路本已开启 L1
- **撤回「NVMe 是封装深睡硬地板」**：APST 启用（`APST status 1`，max PS4/40ms）且 ASPM L1 已开后，封装 C-state C7–C10 仍全 0、`deep_idle_count=0`。硬盘支持 APST、驱动已能启用、链路已开 L1，封装深睡仍不解锁 → 阻塞点在别处（XCPM 对 `0xA5` 伪装平台的封装级策略 / USB XHCI / iGPU RC6，待查）。证据见 [docs/xcpm-cstate-diagnosis.md](docs/xcpm-cstate-diagnosis.md) 第 11、12 节
- 取证方法留档：`log show` 抓不到 Lilu 插件日志；`dmesg` 有效但 `kern.msgbuf` 固定 128K（`msgbuf=` boot-arg 不被采纳）；`-v` 刷屏 9.5 秒即覆盖缓冲区；可用方案为 LaunchDaemon 启动早期 `dmesg` 落盘（取证后已卸载删除）
- **C-state patch 的收益不变**（核心 C7、放电省 0.85W），本版不影响该 patch
- **efi-tahoe 未改动**（未实机验证）
- **回滚**：把 boot-args 改回 `-v debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt ctrsmt=full -vi2c-force-polling` 即可，无二进制变更
- 本版 config 已在实机运行验证（RELEASE kext、无 `-v`、`apst = Yes`）；Windows clone 未跑 ocvalidate（无该二进制）

## v2.13.0 (2026-12-03)
- **XCPM C-state 内存 patch（仅 efi-sequoia）**：`Kernel→Patch` 新增第 4 条 `XCPM tbl_0x1000: enable C7-C10 flags (experimental)`，Find/Replace 把内核 `__DATA` 段 `tbl_0x1000` 的 C7/C7s/C8/C9/C10 五档 flag 字节 `00`→`01`（`Count=1`、`Limit=0`、`Identifier=kernel`、`MinKernel 24.0.0`/`MaxKernel 24.99.99`）。**不改磁盘内核、不改 `Cpuid1Data`**（仍为 `0xA5`），只在每次引导时改内存
- 根因：`Cpuid1Data` 伪装 model `0xA5`(Comet Lake) 使 XCPM `_xcpm_bootstrap` 选中 `tbl_0x1000`，该表 C7~C10 五档 flag 全 0，核心深睡止步 C6、封装 C-state 全 0%。完整证据链（跳转表选表逻辑、两张表逐字节对比、`_xcpm_idle`/`_xcpm_cpu_halt` 与 `requireMaxBusStall` 逆向、patch 点文件偏移）见 [docs/xcpm-cstate-diagnosis.md](docs/xcpm-cstate-diagnosis.md) 第 1~9 节
- **实机验证有效**（2026-12-03，用户回传 `powermetrics`）：核心 C7 residency **25.65%**（patch 前只到 C6）；放电封装功耗 **6.14~6.16W**（patch 前 ~7W，**-0.85W**）；插电 6.51~6.79W（前 7.03W）；续航估算 ~3.1h→~3.3h。无副作用，保留
- **收益被封顶**：封装 C-state 仍全 0%、`machdep.xcpm.deep_idle_count` 仍 0。**原归因「NVMe（BIWIN）无 APST 空闲档」已于同日第三轮取证撤回**：Identify Controller 实测 NPSS=4、APSTA=0x01、PS3=25mW/PS4=3.5mW 均为非工作档 → 硬盘支持 APST，**无需换盘**；真实问题是 NVMeFix 1.1.4 已加载但未发布 `apst`/`quirks` 键（初始化未完成）。详见文档第 10 节，下一步换 DEBUG 版 NVMeFix + `-nvmefdbg` 定位断点
- 已失败并回滚的方案：`Cpuid1Data` 改 `0x8E`(KBL-U) 以改选 `tbl_0x200` —— 插电功耗暴涨 24.75W、C-state 仍 0%，已回滚 `0xA5`（文档第 6 节）
- **efi-tahoe 不含此 patch**（`Kernel→Patch` 仍 3 条 HT 补丁）：Darwin 25 内核偏移未取证，且 Tahoe 从未实机验证
- **系统更新注意**：Find 是 120 字节精确匹配（5 条 24 字节表项，仅偏移 8/32/56/80/104 的 flag 字节 `00`→`01`），内核版本变化可能失配。失配时 patch 不生效（回到 patch 前行为），不会 panic；每次 macOS 更新后需重新确认匹配
- **回滚**：config.plist 中把该条 `Enabled` 改 `false`（或删除该条）即可，无需恢复二进制。实机 ESP 上另有备份 `EFI/OC/config.plist.bak-pre-cstate-patch`
- 本次 Windows clone 未跑 `ocvalidate`（本机无该二进制）；该 config 在 macOS 侧同步 ESP/U350 时已校验通过
- **发布卫生修正（2026-12-03，不改任何 EFI 内容）**：① 补发 v2.11.1 tag/release（此前只有 commit `bb5be96`，无 tag，其内容被混进 v2.12.0 release 正文）；② v2.12.0 release 正文改为只含 v2.12.0 节，并补上原漏掉的 wifi-reset 验证条（commit `4d6d232`）；③ **v2.11.0 tag 原打错位置**（指向 `bb5be96` 即 v2.11.1 的提交），已移到 Tahoe 同步末提交 `69af766`；④ v2.11.0/v2.11.1 tag 时间重设为各自提交当日，使 GitHub releases 列表按版本号正确排序（GitHub 按 tag 创建时间排，不按版本号）。**其他 clone 需 `git fetch --tags --force` 更新这两个 tag**；旧 v2.11.0 tag 取出的 EFI 会多带 v2.11.1 的三项清理，与 release 描述不符，以新 tag 为准

## v2.12.0 (2026-12-01)
- **OpenCore DEBUG → RELEASE（两套 EFI 同步）**。**已实机重启验证通过**（见本节末「重启验证」）——RELEASE 与 DEBUG 功能等价，但 OC 阶段屏幕日志消失属正常现象（`-v` 下 OC 静默几秒后直接进 verbose 内核输出，不是卡死）
- 本地 OpenCore 精确来源已定位：`dortania/build-repo` commit `ebea8248`，**v1.0.9 master nightly，2026-11-08 构建**。定位方法：PE CodeView PDB 路径 `…/Dortania/_work/build-repo/…` 确认来源；官方 acidanthera 1.0.0–1.0.8 逐版本 sha256 均不匹配；遍历 build-repo `builds` 分支 `config.json`（2,847 个 OpenCore 构建）中 2025-03→2026-11 的 71 个候选，`OpenCorePkg-ebea824` 的 DEBUG 包 5/5 文件 sha256 与本地完全一致
- 替换 5 个文件（同 commit 配对 RELEASE 包 `OpenCore-1.0.9-RELEASE.zip`，sha256 `647cb6ba6aed…`）：`BOOT/BOOTx64.efi` 53,248→24,576 B、`OC/OpenCore.efi` 872,448→630,784 B、`OpenRuntime.efi` 36,864→24,576 B、`OpenCanopy.efi` 151,552→114,688 B、`ResetNvramEntry.efi` 57,344→45,056 B。两套 EFI 各 5 个，共 10 个文件，替换后与 RELEASE 源逐字节一致。`HfsPlus.efi`（Apple 原版）、`apfs_aligned.efi`（第三方，不依赖 OC 构建类型）不动
- `Misc.Debug`：`Target` 67→**1**（关 FileLog + 屏幕日志，只留内存日志，**彻底停止向 ESP 写 `opencore-*.txt`**）、`SysReport` true→**false**（sequoia；tahoe 原已 false）、`DisplayLevel` 0x80000002→**0x80000000**。`AppleDebug`/`ApplePanic`/`DisableWatchDog` 不动（XNU 侧开关，与 OC 构建类型无关）
- **首次运行 `ocvalidate`**（官方 1.0.8，1.0.9 尚未发布；schema 兼容），修复 2 个此前未发现的问题：`Kernel->Add[32]` ForbiddenItlwm 条目多了 `BundleIdentifier` 字段（`Kernel.Add` schema 无此字段，是 `Kernel.Force` 的），删除；`Kernel->Add[33]` BTLEAdvFixup 的 Comment 含 em-dash `—`（ocvalidate 要求 ASCII），改 `-`。结果：efi-sequoia 3→1 issue（剩余 `SystemUUID is borked` 是 `REPLACE_ME` 发布占位符，设计使然）；efi-tahoe 0 issue
- **修正 v2.11.1 的表述**：ROM `<string>`→`<data>` 改动经 ocvalidate 实测**不改变**校验结果（1.0.8 schema 对 `<string>` 也接受），之前写的「ocvalidate 唯一会报错项」不准确。改动本身仍正确（OC `ParseGenericROM` 读 data 类型，填真实 ROM 时 `<string>` 形式会出错），保留
- **回滚**：从本 commit 之前（`bb5be96`）取 5 个 DEBUG 二进制（sha256 前 16 位见下表）覆盖 ESP `EFI/BOOT/` 和 `EFI/OC/`，并把 `Misc.Debug.Target` 改回 67、`SysReport` 改回 true（sequoia）。重启失败时从 U350 恢复盘引导执行此操作
  | 文件 | DEBUG sha256 (前 16) |
  |---|---|
  | `BOOTx64.efi` | `c4c8e264ad0f59ea` |
  | `OpenCore.efi` | `5af6acdaabdf02f8` |
  | `OpenRuntime.efi` | `12b9c3048bf4cd21` |
  | `OpenCanopy.efi` | `2f1e051b8339803e` |
  | `ResetNvramEntry.efi` | `5217eff381595ecd` |
- **内置盘 ESP 已同步（2026-12-01）**：DEBUG 状态备份在 ESP `EFI/OC/backup-debug-20261201/`（5 个 OC 二进制 + `HfsPlus.efi` + `config.plist` + `ECEnabler.kext.diag`，sha 逐一校验）；从仓库 `f69fa34` 覆盖 5 个 RELEASE 二进制 + `config.plist` + ECEnabler 普通版，同步后 9/9 文件与仓库逐字节一致，ESP 上的 `config.plist` 经 ocvalidate 校验 1 issue（`SystemUUID=REPLACE_ME` 占位符）。审计时未确认的 ESP 日志堆积实测为 **29 个 `opencore-*.txt`（7.2 MB）+ SysReport（1.0 MB，2026-11-27 硬件快照）**，已清理，ESP 69→61 MiB；SysReport 留档在仓库外 `~/code/Ai/matebook-x-pro-2023-opencore-efi-esp-archive/SysReport-20261127/`。`BackupSbb.bin`（11 MB BIOS 备份）保留。注：内置盘 ESP 的 SMBIOS 也是 `REPLACE_ME`，与仓库一致，覆盖无风险
- **重启验证通过**（2026-12-01，内置盘 RELEASE 引导，重启后 up 7 min 取证）：`kern.bootargs` 8 项、无 `-btleadvoff`；`kmutil showloaded` 中 ECEnabler 为 `com.1Revenger1.ECEnabler (1.0.6)`，`.diag` 版 0；`ioreg` 中 `ECEDIAG_*` = 0（`HECB_OEMFIX_*` 6 个仍在，属 HuaweiECBattery，不在本次范围）；电池 3832/3832 mAh、DESAY / HB5781P1EEW-31T；`VoodooI2CHIDDevice` 2 个（触控板 + 触屏各 1）；WiFi Connected（itlwm 2.4.1_forbidden，802.11ac）；蓝牙 On、Vendor ID 0x004C、固件 v12490；`/Library/Logs/DiagnosticReports/` 无 panic。**FileLog 已停**：重启后挂载 ESP，`opencore-*.txt` 仍为 0、无 SysReport，ESP 61 MiB 不变；ESP 上 `OpenCore.efi`/`BOOTx64.efi` sha 与仓库一致（仍为 RELEASE）。U350 恢复盘的 RELEASE 引导**未单独验证**（与内置盘同一套二进制，config 仅 SMBIOS 不同）
- **U350 恢复盘已同步（2026-12-01）**：整盘 EFI 备份到 `EFI.old-v2110-debug-20261201/`（169/169 文件，8 个关键文件 sha 一致；原有 `EFI.old-cputemp-20261126-050727/` 保留）。5 个 RELEASE 二进制 + ECEnabler 普通版与仓库逐字节一致。**`config.plist` 未整文件覆盖**（U350 的 SMBIOS 四字段是真实值），改为 plistlib 原地改 5 键：删 `Kernel.Add[32].BundleIdentifier`、`Add[33].Comment` em-dash→`-`、`Misc.Debug.Target` 67→1、`SysReport` true→false、`DisplayLevel` 0x80000002→0x80000000。校验：新 config vs 旧备份恰好 5 处变化、vs 仓库 HEAD 只差 SMBIOS 4 字段、SMBIOS 四字段 sha256 指纹操作前后 4/4 一致（指纹存仓库外）、ocvalidate **No issues found**。清理 6 个 `opencore-*.txt`（1.5 MB）+ SysReport（1.2 MB，已留档仓库外）
- docs: 上游 issue #131 已提交（BTLEAdvFixup 与 IntelBTPatcher 的 Lilu multiroute 路由冲突，含两版 panic 实证与根因分析）→ https://github.com/retropineaple/ForbiddenItlwm/issues/131
- **验证：wifi-reset workaround 在 ForbiddenItlwm 0.7.0 下仍必需，保留**（2026-12-01 实机冷启动）。禁用方式 `launchctl bootout` + `disable`（持久化；legacy `unload` 不写 launchd 禁用库，`RunAtLoad` plist 下次开机会重新加载，测试无效）。禁用后冷启动，开机 20:01:43，至 20:07 手动重载 daemon 前：`ifconfig en0` `inactive`、`system_profiler SPAirPortDataType` Status **Off**、扫描 **0** 个网络（有线 en2 在位，默认路由走 en2）。手动重载后：20:07:44 执行 off→on，20:07:58 取得 DHCP 租约，Status Connected，扫描 **32** 个网络。**结论：0.7.0 未修复冷启动 scan HALTED，daemon 必须保留。** 取证注意：`networksetup -getairportnetwork en0` 在本驱动下恒报 `not associated`（连上时亦然），不可用作判据，用 `system_profiler` 的 Status 和 `ipconfig getsummary en0` 的 `LeaseStartTime`

## v2.11.1 (2026-12-01)
- hygiene: efi-sequoia 全量配置审计后的三项清理（无功能变更，已随 v2.12.0 实机重启验证通过）
  1. `config.plist` `PlatformInfo.Generic.ROM` 由 `<string>REPLACE_ME</string>` 改为 `<data></data>`（与 efi-tahoe 一致）。原写法不符合 OC schema（`ROM` 须为 data；`plutil` 宽松所以之前未暴露）。**v2.12.0 修正**：ocvalidate 实测对此不报错，此项是静态分析结论而非 ocvalidate 结果
  2. `docs/upstream-issue-btleadvfixup-panic.md:62` 主机名/设备名改占位符（该行是脱敏提醒，但自身把真实主机名写进了公开仓库）
  3. ECEnabler：自制裁剪诊断版（`com.1Revenger1.ECEnabler.diag` / `ECEnablerDiag`，67 KB，25 个 `ECEDIAG_*` ioreg 属性 + 额外 patch `AppleACPIPlatform`）换回上游 1.0.6 正式 release（29 KB，`ECEnabler`）。依据：两者核心 patch 符号 `AppleACPIEC::ecSpaceHandler`×2 与 `OSBundleLibraries` 完全一致；诊断模块是早期调电池驱动时硬编码 `HWEC.B0CT…EPWS` 的探测代码，HuaweiECBattery 现自行经 `AcpiEvaluateObject` 读 `ECCD`/`ECBM`，纯冗余。二进制 sha256 `af2a3a6790a3…`；上游 zip sha256 `e21149519856…`。`_CodeSignature/CodeResources`（本地构建的空壳）一并删除
- 审计中确认但**未处理**的事实：OpenCore 5 个二进制全部是 `dortania/build-repo` macOS runner 的 **DEBUG** 构建（PDB 路径 `…/DEBUG_XCODE5/…`），`Misc.Debug` 为 DEBUG 全开配置（`Target=0x43` 含 FileLog，`SysReport=true`），每次启动向 ESP 写日志。**已在 v2.12.0 处理**（当时判断「属 1.0.8 master 2026-09 区间」不准确，实际为 1.0.9 / 2026-11-08）
- 审计报告其余结论：无 panic / 功能失效级缺陷；`ig-platform-id` 与 ECDT Delete 在当前 config 中本就不存在（WhateverXe 走 `WhateverXeDeviceSelection`）；电池下溢修复经反汇编 `0x4a8c–0x4aaa` 证实；HT 内核补丁与 CpuTopologyRebuild 上游 `patches_ht.plist` 逐字节一致

## v2.11.0 (2026-12-01)
- **efi-tahoe 全量同步 efi-sequoia 的修复（7 项，每项独立 commit）**。回滚点：tag `tahoe-pre-sync-20261201`。**全部未实机验证**——无 Tahoe 环境，仅确认配置与二进制同步，不宣称任何功能正常。
  1. WhateverXe 0.8.0 → 0.8.6（冷启动 eDP 花屏修复；二进制 sha256 与 Sequoia 一致）
  2. Goodix 触控板/触屏：补 `SSDT-TPD0/TPL1` + 拷贝 Sequoia 定制 VoodooI2C（含 3 插件，PMCSR D0 上电 50ms）+ VoodooI2CHID（reset 超时 12s→2s）；config 加 2 条 ACPI Add
  3. SMCLightSensor `Enabled=false`（ALSD 隐藏 ACPI0008 时不应启用，与 Sequoia 一致）
  4. WhateverXe `MinKernel` 25.7.0 → 20.0.0（与 Sequoia 一致；原值导致 26.0–26.6 完全不注入）
  5. USB：禁用 USBToolBox + UTBMap，启用 USBMap（10/10 端口映射与原 UTBMap 逐项核对一致后才切换）
  6. 电池整组：HuaweiECBattery 1.4.2 + `SSDT-BATT/Q38` + 2 条 ACPI Patch（`BAT0 _STA→XSTA`、`HWEC _Q38→XQ38`）+ SMCBatteryManager `Enabled=false`
  7. IntelBTPatcher / IntelBluetoothFirmware 2.5.0 → 2.5.3
- 同步后静态核对：两套 `ACPI.Add` 15/15、`ACPI.Patch` 54/54 完全一致；`Kernel.Add` 差异仅剩 AppleALC（Sequoia 独有）/ ForbiddenItlwm vs itlwm / PS2 Mouse+Trackpad 启用状态；boot-args 差异仅 `-ibtcompatbeta revpatch=sbvmm`；Tahoe 独有 `apfs_aligned.efi` + `EnableJumpstart=false`（原配置，未动）
- **明确记录的风险（全部未验证）**：
  - 自研 HuaweiECBattery 1.4.2 基于 macOS 15.5 SDK 构建，仅在 Darwin 24.6 实测；**跨 Darwin 24→25 能否加载、能否读取 HWEC EC 未知**，为本次同步风险最高项
  - WhateverXe 0.8.6 的冷启动修复仅在 Darwin 24.6 实测；**MinKernel 下调后 26.0–26.6 能否加载并驱动 Iris Xe 未知**；原 `25.7.0` 下限可能是上游对 Tahoe 的真实要求，未找到 release-note 证据
  - 定制 VoodooI2C 二进制仅在 Darwin 24.6 实测
  - 未运行 `ocvalidate`（本机无该工具）
- 其他机器：历史已在 v2.10.1 后重写（清除 GitHub 历史中的 SMBIOS），其他 clone 需 `git fetch && git reset --hard origin/main && git fetch --tags --force`

## v2.10.1 (2026-12-01)
- chore: 裁剪冗余蓝牙 kext —— efi-sequoia 的 `BTLEAdvFixup.kext` 改为 `Enabled=false`（保留条目便于回滚），boot-args 去掉 `-btleadvoff`（9→8 项，该参数仅被 BTLEAdvFixup 解析）
- 依据（反汇编 BTLEAdvFixup 0.9.3 + Lilu 源码核对）：`-btleadvoff` 下 `onPatcherLoad` 回调第一条有效指令即 `PE_parse_boot_argn("-btleadv")` 失败 → 直接 ret，**零路由**；运行时佐证：ioreg 全树无任何 `BTLEAdv*` 属性、`BTLEAdvFixup` IOService 节点未注册。即该 kext 此前只是"已加载但零功能"
- **附带定位 `-btleadv` panic 根因**：`IntelBTPatcher::processKext` 对 `IOUSBHostDevice::deviceRequest` / `IOUSBHostPipe::io` / `IOUSBHostPipe::initWithDescriptorsAndOwners`×2 做 `routeMultiple`（Auto 类型，近距离自动选 Short 跳转）；BTLEAdvFixup 在 `-btleadv` 下 route **完全相同的 4 个函数** → 命中 Lilu `kern_patcher.cpp:425` 的 "previous plugin had short jump type on a multiroute function" PANIC。**结论：IntelBTPatcher 与 BTLEAdvFixup(-btleadv) 互斥，不可共存**（基于二进制+源码分析，未做 `-ibtcompatoff -btleadv` 实机验证）
- 保留 BlueToolFixup（patch 用户态 bluetoothd 的 vendor/badchipset 检查，`Vendor ID: 0x004C` 识别靠它；board-id 白名单分支对本机 `Mac-5F9802EFE386AA28` 是 no-op 但无害）、IntelBTPatcher（HCI 命令注入，v2.6.0 记录的 BLE 鼠标配对改善依赖它）、IntelBluetoothFirmware（AX211 固件 `ibt-0040-0041.sfi`）
- efi-tahoe 无需变更（本就不含 BTLEAdvFixup）
- ESP 回滚备份：`config.plist.bak-pre-btleadv-cut-20261201-082509`（ESP `/EFI/OC/` 内）
- U350 恢复盘（`/Volumes/1401/EFI/OC/config.plist`）同步：PlistBuddy 原地只改 3 键（`Enabled`、`Comment`、`boot-args`），SMBIOS 四字段指纹改前后一致（sha256 `01c577d6…`），与仓库 config 差异仅剩 SMBIOS 4 字段；回滚备份 `config.plist.bak-pre-btleadv-cut-20261201-084753`
- 蓝牙最小集合：IntelBluetoothFirmware + BlueToolFixup + IntelBTPatcher（4→3）
- **重启验证通过**（MateBook X Pro 2023 / macOS 15.8.3，重启后 up 4 min 取证）：`kmutil showloaded | grep -c BTLEAdv` = 0；`kern.bootargs` 为 8 项、无 `-btleadvoff`；BlueToolFixup / IntelBTPatcher / IntelBluetoothFirmware 仍加载；`system_profiler` 控制器 State:On、Vendor ID 0x004C、HUAWEI Mouse + iPhone + AirPods×2 均在配对列表；本次启动无新 panic（最新 panic 文件仍为 `Kernel-2026-12-01-050213.panic`）；AirDrop 实测可用（用户手动实测）

## v2.10.0 (2026-12-01)
- feat: WiFi 驱动升级 ForbiddenItlwm 0.6.0 → 0.7.0-beta.1（efi-sequoia），消除旧版 AWDL 调度器长期高占空空转
- 证据：升级前 `dmesg` 持续刷 `LQM-WiFi:AWDL Active Time 4558ms(75%)` + 每秒 `Did not get AW start event` 告警；升级后该两类日志消失，`ifconfig awdl0` 为 `inactive`、日志转为 `AWDL is Off`（空闲时真正休眠）
- chore: boot-args 精简 27 → 9 项，删除整套 `-itlawdl*`/`itlawdl*=N`（上游 0.7.0 BOOT-FLAGS.md 确认这些已转为驱动内置默认值）+ 无效的 `-btlfxa2dpcheck`（上游查无定义）
- **known-issue: AirDrop 的 BLE 广播（`-btleadv`）在本机触发 kernel panic，BTLEAdvFixup 0.9.9 与 0.9.3 两版同现，故 boot-args 保持 `-btleadvoff`（AirDrop BLE 关闭）**
  - panic 原文：`panic(... caller ...): Lilu   patcher: @ previous plugin had short jump type on a multiroute function, this is not allowed`
  - 崩溃栈：`Lilu KernelPatcher::routeMultiple` ← `org.forbiddenitlwm.BTLEAdvFixup ::$_0::__invoke`（patcher 在初始化 bluetoothd multiroute 时崩，发生在系统启动早期 `Mac OS version: Not yet set`）
  - 两份 panic 实证：`Kernel-2026-12-01-044510.panic`（BTLEAdvFixup **0.9.9** + `-btleadv`）、`Kernel-2026-12-01-050213.panic`（**0.9.3** + `-btleadv`），崩溃点字节级相同；boot-args 均含 `keepsyms=1`
  - 根因判定：**已证实**是 Lilu multiroute 路由冲突（某个先加载的 Lilu 插件已用 short-jump 路由同一函数），**非** BTLEAdvFixup 与 15.8.3 的版本不兼容（两版 strings 均无硬编码系统版本串，排除版本匹配失败假设）
  - **待验证**：具体哪个「previous plugin」占用了该 multiroute 未锁定；同机加载 17 个 Lilu 插件，蓝牙相关且先于 BTLEAdvFixup 的有 `BlueToolFixup`(序3)、`IntelBTPatcher`(序7，patch `IOBluetoothHostController::FindQueuedRequest`)，为头号嫌疑但无直接证据，留待上游符号分析
  - 止损状态：`-btleadvoff` 下 patcher 不路由 bluetoothd，panic 触发路径消失，WiFi（不依赖 `-btleadv`）完全不受影响
  - AirDrop 实测：内置盘最终配置（0.7.0 + BTLEAdvFixup 0.9.3 + `-btleadvoff`）重启后 AirDrop 向 iPhone 传照片成功（BLE 发现走其它路径），故 `-btleadvoff` 关闭 BTLEAdvFixup 对 AirDrop 无实际影响
  - 上游反馈：已整理 issue 草稿（环境 + 复现 + panic 栈 + Lilu 插件清单），待提交 retropineaple/ForbiddenItlwm
- 版本取舍：BTLEAdvFixup 本机现用 0.9.3（0.9.9 本地副本已全部清除，因 panic 下版本无差别未重新下载）；ForbiddenItlwm 0.7.0 保留
- 仅 efi-sequoia 更新（已本机实测重启）；efi-tahoe 未动
- 回滚备份：`config.plist.sequoia.bak-pre-bootargs-20261201-043457`（精简前完整 27 项 boot-args）

## v2.9.1 (2026-11-28)
- fix: 电池状态偶发永久停摆（HuaweiECBattery poll timer 被排到约 49 天后）—— efi-sequoia 的 HuaweiECBattery.kext 更新为含下溢修复的 Release 1.4.2
- 根因：BatteryManager sync 分支 `NormalPollInterval(10000) - (2+timerDelta)*QuickPollInterval(1000)` 在 `timerDelta∈[9,54]` 时 uint32 下溢（10000-(2+9)*1000 = -1000 → 4294966296ms），`setTimeoutMS` 返回成功但 timer 实际排到约 49 天后，不再触发
- 定位：AML 插桩（7 个 ACPICA 入口全部成对返回）+ timer/lock 锚点锁定到 `[SCHED] sync delta=9` 后静默；timerDelta = 距上次 SMC 读取的秒数，故停摆总在 Stats/iStat 等读取活跃后 9~54 秒出现
- 修复：`delay = subtract >= NormalPollInterval ? QuickPollInterval : NormalPollInterval - subtract`，把下溢区间钳到 1 秒
- 实测验证：MateBook X Pro 2023 / macOS 15.8.3 Sequoia，Debug 插桩版连续 30 分钟，919 次落在原 bug 窗口（delta≥9）的 sync 全部钳制为 delay=1000 且正常接续下一轮 TICK，0 停摆；随后移除 `-liludbg`/`-hecbatdbg` 调试参数并换回 Release 版（VersionInfo=REL-142）
- 仅 efi-sequoia 更新（已本机实测）；efi-tahoe 未动（无 Tahoe 环境，未实测，不宣称修复）
- 自研驱动源码（基线+修复两个 commit）在 https://github.com/a137460387/HuaweiECBattery （private）

## v2.9.0 (2026-11-27)
- fix: 冷启动 Apple logo 斜块花屏（内置 eDP 面板 bring-up 失败）—— efi-sequoia 的 WhateverXe 0.8.2 升级到上游 0.8.6
- 根因：WhateverXe 0.8.2 在 Raptor Lake-P（i7-1360P，8086:A7A0）冷启动时，framebuffer modeset 抢占控制器 work-loop gate，导致 eDP 时钟变更被拒、mode set 失败、面板送出错误 stride/tiling 的 framebuffer（Apple logo 被斜切平铺成碎块）
- 修复：0.8.3+ 的 cold-clock 独立路径（上游 commit f49ff77ad3，adlnSetColdClock），冷启动时钟变更不再等待该 gate
- 实测验证：MateBook X Pro 2023 / macOS 15.8.3 Sequoia，冷启动 Apple logo 正常点亮、进系统、Metal 2 加速正常；0.8.6 EFI 同步到内置盘 ESP 后拔 U350 独立引导通过
- 仅 efi-sequoia 升级（已本机实测）；efi-tahoe 保持 0.8.0（无 Tahoe 环境，未实测，不宣称修复）
- WhateverXe-Graphics 系统盘组件需同版本配套，重装/恢复后重新安装

## v2.8.2 (2026-11-26)
- docs: VoodooSOF（macOS Intel SOF/DMIC 驱动）Phase 0 止损，记录 IOPCIFamily 架构 blocker
- 根因：macOS IOPCIDevice::open() 独占语义，同一 PCI function 不允许第二 driver open；不 open 则 BAR MMIO 全读 0xffffffff（IOPCIUseDeviceMapper=Yes）
- 4 次重启实测：无 open→GCAP 全 1；有 open→AppleHDA 扬声器失效；回滚后恢复
- 结论：内置 DMIC 在 macOS 下无可行内核驱动路径（除非 Lilu hook IOPCIFamily，风险过高不采用）
- 替代方案不变：iPhone 连续互通麦克风、USB 麦克风、蓝牙耳机 HFP
- 无 EFI 变更；VoodooSOF 源码+证据留档 macOS ~/code/Ai/VoodooSOF/

## v2.8.1 (2026-11-26)
- docs: 内置麦克风确认为硬件架构限制（PCH DMIC/Intel SOF，非 HDA codec），AppleALC 不可修
- 证据：Linux NHLT 4ch DMIC + Windows Intel SST LINKTYPE_02 + macOS num-internal-mics=0 三系统交叉验证
- 替代方案：iPhone 连续互通麦克风（已可用）、USB 麦克风、蓝牙耳机 HFP
- 无 EFI 变更；诊断报告在 macOS 本机 ~/code/Ai/AppleALC/MIC-FIX-REPORT.md（含 evidence/ 目录，U350 恢复盘有同步副本）

## v2.8.0 (2026-11-26)
- fix: XeCompilerAdapter "unsupported serialized request" 崩溃（Atoll 媒体渲染闪退根因）
- adapter.dylib 3 字节二进制 patch：跳过 gate1 size==216 白名单 + 两处 AIR extent 反向区间检查
- 发布在 WhateverXe-Graphics fork：v0.4.5-serialized-fix.1（含校验安装脚本+回滚说明）
- 系统盘补丁（/Library/GPUBundles/），非 EFI 组件；恢复/重装后需重新安装
- 验证：Atoll+媒体+悬停、照片、40 pipeline 压测全过；局限：原版对照未复现（见修复报告 §2.6）

## v2.7.0 (2026-11-26)
- feat: CPU 温度读取（TC0P，ECCD mailbox 命令 0x61，单位 0.1°C）
- feat: 双风扇转速读取（F0Ac/F1Ac，ECCD 命令 0x7C，RPM）
- fix: ACPICA 输入参数数组步长 16B→24B（Apple 侧 sizeof(ACPI_OBJECT)=24）
- fix: CPU 温度阈值 125→1250（raw 单位为 0.1°C 非整数°C）
- 推荐 Stats app 实时监控温度/风扇

## v2.6.0 (2026-11-26)
- fix: WiFi 启动后 scan HALTED 问题（LaunchDaemon 自动重置 workaround）
- fix: IntelBTPatcher 启用 + btleadvoff（BLE 配对改善）
- fix: 华为 BLE 鼠标配对成功（重置鼠标清除旧 bond 后重新配对，非固件限制）
- feat: 灵动岛 Atoll 推荐（非 EFI 组件，README 提及）

## v2.5.0 (2026-11-26)
- feat: 触摸屏修复（Goodix GXTP738X, I2C-1, SSDT-TPL1）
- feat: VoodooI2CTouchscreenHIDEventDriver 绝对坐标触摸事件
- 触控板+触屏同时工作无冲突

## v2.4.0 (2026-11-25)
- perf: Goodix reset 超时从 12s×2 缩短到 2s×1，启动从 60+s 降回 ~30s
- fix: USBToolBox 替换为 USBMap（消除 waitForMatchingService 超时）
- fix: D0 上电 delay 10→50ms 改善冷启动稳定性
- chore: 清理所有诊断属性代码

## v2.3.0 (2026-11-25)
- feat: 触控板完全修复（Goodix GXTP7863，从未工作到光标+手势完整）
- fix: I2C控制器D3hot→D0上电（PMCSR动态定位，替代硬编码偏移）
- fix: LPSS硬复位清除wedged总线状态机
- fix: polling时序隔离（init期间暂停polling，避免总线竞争）
- fix: post-reset SET_POWER（Linux i2c_hid parity）
- fix: 跳过Goodix不支持的GET_REPORT（避免总线卡死）
- fix: contact_count越界钳位（防panic）
- feat: HID子模块升级（Surface/Button Switch支持）
- 启用SSDT-TPD0
- 启动稳定性改善（PMCSR安全写入）

## v2.2.0 (2026-11-25)
- feat: 自定义 AppleALC layout 99（Conexant CX11970）
- fix: 内置扬声器无声/音量小（正确路径 0x26←0x23 + 0x1d←0x22）
- fix: 耳机插拔自动切换（组合输出组 + unsol verb）
- fix: Apple Music 播放无声（声卡路径修正后恢复）
- 已知限制：USB 扩展坞音频需手动切换；蓝牙耳机 Apple Music DRM 限制

## v2.1.0 (2026-11-25)
- fix: OEM/型号读取（ACPI_OBJECT Buffer 紧凑布局 Length@4/Pointer@8）
- feat: Manufacturer = DESAY, DeviceName = HB5781P1EEW-31T
- 电池信息全链路完成：容量/电压/循环/温度/序列号/OEM/型号/90W 全部真实值

## v2.0.0 (2026-11-25)
- feat: 电池温度实时读取（B0TM, 0.1K 单位）
- feat: 适配器功率修正为 90W（B0PW u24 LE mW）
- feat: 序列号改为 4 位 hex 格式（与固件 ECBM 一致）
- fix: AC 状态判断（adapterCount>0 时 EPWS 回退被跳过）
- fix: 启动卡死（OSDynamicCast(IOACPIPlatformDevice) 跨 kext metaClass 阻塞）
- fix: 启动早期 ACPICA 求值卡死（30s 门闩）
- fix: AC 插回瞬间电量突降（容量防抖）
- perf: AC 拔插响应从 ≤60s 优化到 ≤10s（NormalPollInterval 10s）
- chore: 清理诊断属性，发布干净正式版

已知限制：电池 OEM/型号仍显示 Unknown（EC 数据有效，ACPICA Buffer 求值问题待修复）。

## v1.0.0 (2026-11-25)
- 初始发布：HuaweiECBattery 电池驱动 + OpenCore EFI