# Upstream issue draft — BTLEAdvFixup kernel panic with `-btleadv`

> 草稿，供本机留档与提交前审阅。目标仓库：retropineaple/ForbiddenItlwm
> 事实分级：【已证实】有 panic log / 文件 / 命令输出支持；【待验证】尚无直接证据。

## Title
BTLEAdvFixup panics at boot with `-btleadv`: "Lilu patcher: previous plugin had short jump type on a multiroute function" (0.9.3 and 0.9.9, macOS 15.8.3 / AX211)

## Environment 【已证实】
- Hardware: Huawei MateBook X Pro 2023, Intel i7-1360P, WiFi Intel **AX211** (CNVi, PCI 8086:51F0)
- macOS: **Sequoia 15.8.3 (build 24H241)**, Darwin 24.6.0 (xnu-11417.140.69.713.47~2)
- OpenCore SMBIOS: MacBookPro16,2
- Lilu: **1.7.3**
- ForbiddenItlwm: **0.7.0-beta.1**
- BTLEAdvFixup: reproduced on **both 0.9.9 and 0.9.3**
- boot-args at panic: `-v debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt ctrsmt=full -vi2c-force-polling -btleadv`
  - 注意 `keepsyms=1` 已启用，故此 panic 与 release notes 中 "#121 BTLEAdvFixup without keepsyms=1" 的那个 panic **不是同一个**。

## Summary 【已证实】
启用 `-btleadv` 后，系统在启动早期（`Mac OS version: Not yet set`，即 bluetoothd patch 阶段）必 panic。移除 `-btleadv`（用 `-btleadvoff`）则稳定开机。BTLEAdvFixup 0.9.9 与 0.9.3 两个版本表现完全一致，排除"某一版本引入的回归"。

## Panic string (identical across both versions) 【已证实】
```
panic(cpu N caller 0x...): Lilu   patcher: @ previous plugin had short jump type on a multiroute function, this is not allowed
```

## Backtrace (trimmed, from Kernel-2026-12-01-044510.panic, BTLEAdvFixup 0.9.9) 【已证实】
```
as.vit9696.Lilu : KernelPatcher::setupKextListening + 0x12ae
as.vit9696.Lilu : KernelPatcher::routeMultiple + 0x1e
org.forbiddenitlwm.BTLEAdvFixup : $_0::__invoke + 0x91
as.vit9696.Lilu : LiluAPI::onEntitlementRequest + 0x27d
...
Kernel Extensions in backtrace:
  as.vit9696.Lilu(1.7.3)
  org.forbiddenitlwm.BTLEAdvFixup(0.9.9)
    dependency: as.vit9696.Lilu(1.7.3)
```
第二份 `Kernel-2026-12-01-050213.panic`（BTLEAdvFixup **0.9.3**）崩溃点字节级相同，仅 kext 版本号与 slide 不同。

## Reproduction 【已证实】
1. ForbiddenItlwm 0.7.0-beta.1 + BTLEAdvFixup (0.9.9 或 0.9.3)
2. boot-args 含 `-btleadv`
3. 重启 → 启动早期 panic（两次独立复现，分别用两个 BTLEAdvFixup 版本）
4. 改 `-btleadvoff` → 稳定开机

## Analysis
- 【已证实】panic 来自 Lilu 的 `routeMultiple`，报 "previous plugin had short jump type on a multiroute function"——即**另一个先加载的 Lilu 插件**已对同一函数用 short-jump 方式做了路由，导致 BTLEAdvFixup 的 multiroute 被拒。
- 【已证实】排除"BTLEAdvFixup 与 15.8.3 版本不兼容"假设：两版二进制 strings 均无硬编码系统版本串（无 `15.8`/`24H` 等），不走版本匹配路径。
- 【已证实 2026-12-01 二进制+源码分析】"previous plugin" = **IntelBTPatcher** 2.5.3。`CIntelBTPatcher::processKext` 用 `routeMultiple`（Auto 类型）路由 `IOUSBHostDevice::deviceRequest`、`IOUSBHostPipe::io`、`IOUSBHostPipe::initWithDescriptorsAndOwners`（ConfigurationDescriptor 版与 SuperSpeedEndpointCompanionDescriptor 版）；BTLEAdvFixup 的 onKextLoad 回调（`$_0::__invoke`@0x760）在 `-btleadv` 下 route **完全相同的 4 个函数**。Lilu `routeFunctionInternal` 的 Auto 类型在钩子距目标 ≤2GB 时选 SmallJump，故前者落为 `JumpType::Short`，后者触发 `kern_patcher.cpp:425` PANIC。同机 BlueToolFixup 只 route `_cs_validate_page`（Long），不在此冲突面内。
  - 本机止损：v2.10.1 已将 BTLEAdvFixup 设为 `Enabled=false`（`-btleadvoff` 下它本就零路由，见 CHANGELOG）。
  - 【待验证】未做 `-ibtcompatoff -btleadv` 实机对照启动来直接确认 panic 消失。
  - 注意：本机 `/Library/Logs/DiagnosticReports/Retired/*.panic` 为 stackshot JSON 格式，`panicString` 为压缩数据，上文的 panic 原文/回溯来自 panic 发生时的屏幕/控制台记录，无法从该文件二次复核。

## Question to maintainer
在同时加载 IntelBTPatcher（或其它蓝牙 Lilu 插件）的环境里，BTLEAdvFixup 的 bluetoothd multiroute 是否与之冲突？是否有推荐的加载顺序或 route 方式规避？

## Attachments to include when filing
- 两份完整 panic log（本机 `/Library/Logs/DiagnosticReports/Retired/Kernel-2026-12-01-044510.panic` 与 `...-050213.panic`）
- 完整 Lilu 插件清单与加载顺序

> ⚠️ 提交前脱敏：原始 panic log 含主机名（`luoguangyudeMacBook-Pro`）、设备名（`Luo-iPhone`）、内网 IP（`192.168.31.x`）、MAC 地址、WiFi SSID/BSSID。filing 到公开 issue 前务必替换为占位符。
