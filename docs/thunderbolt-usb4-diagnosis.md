# 雷电 / USB4 口能力诊断（MateBook X Pro 2023）

> **结论：未定论——缺一个真雷电设备验证。** 已确认的硬事实：BIOS 雷电开关打开、雷电 PCIe 根口 `TRP0`/`TRP2` 存在且 ACPI `_STA=15`、但 ACPI/PCI 层**没有 NHI（雷电主机路由器）节点**，macOS 未加载 `AppleThunderboltNHI`。手头用来测试的"USB4/雷电兼容 NVMe 盒"实为 Realtek RTL9210 纯 USB 桥，**不具雷电隧道能力**，因此无法用它判定雷电通不通。
>
> 取证日期 2026-12-08，macOS Sequoia 15.8.3。所有结论附实测输出。

## 1. 已确认事实

| 项 | 实测 | 判定 |
|---|---|---|
| BIOS「雷电和USB端口」 | 打开 | 固件层允许雷电 |
| 雷电根口 `TRP0@7` / `TRP2@7,2` | `pci8086,a76e` / `pci8086,a72f`，`class-code=060400`（标准 PCI 桥），`IOPCIHotPlug=Yes`，`IOPCIHPType=33` | 根口存在、支持热插拔 |
| ACPI 节点 `TRP0@70000` / `TRP2@70002` | `_STA = 15`（存在且启用）、`acpi-pci-pm=Yes`、`acpi-wake-gpe=105` | 未被 ACPI 禁用 |
| 下游 `PXSX@0` | ACPI `_STA=0xFFFFFFFF`，但 PCI 层无对应设备 | ACPI 占位，无实际设备 |
| NHI 主机路由器 | ioreg 中 `AppleThunderboltNHI`/`IOThunderboltNHI` 计数 **0**；无 `pci8086,a7xx` 之外的雷电 NHI | **缺失** |
| `system_profiler SPThunderboltDataType` | `Thunderbolt/USB4: No drivers are loaded.` | 雷电栈未起 |
| 根口链路状态 | `IOPCIExpressLinkStatus=4097 (0x1001)`：speed_gen=1、**width=0** | 链路上无设备 |

## 2. 关键排除：测试用的"雷电"硬盘盒不是雷电设备

插入 ACASIS（型号 TBU405Pro）USB4/雷电兼容 NVMe 硬盘盒后实测：

- `diskutil info disk4` → **`Protocol: USB`**（对比内置盘 `Protocol: PCI-Express`）
- USB 树：`PCI Device ID: 0xa71e`（PCH xHCI）、`Product ID: 0x9210`、`Vendor ID: 0x0bda`（Realtek）
- 驱动栈：`IOUSBMassStorageDriverNub → IOUSBMassStorageUASDriver → IOSCSITargetDevice`（UAS/SCSI，非 NVMe 直连）
- 链路仅 **5 Gb/s**（USB 3.2 Gen1），未到 Gen2 10 Gb/s
- ACPI 路径：`_SB/PC00/TXHC@d0000/RHUB@0/SS02@3` —— 走 PCH 原生 xHCI
- **RTL9210 是纯 USB↔NVMe 桥，物理上无雷电/USB4 隧道能力**；型号带 "TB" 属命名误导

→ 该盘全程走 USB，**不能用于验证雷电**。此结论也修正了此前"雷电不可用"的过早判断。

## 3. 当前准确状态

- 雷电 USB-C 口**可作 USB 使用**（U 盘、USB 硬盘盒、扩展坞 USB 部分均正常）。
- **雷电协议隧道是否可用 = 未知**。不利信号：ACPI 无 NHI 节点、`AppleThunderboltNHI` 不加载（真 Mac 两者均有）。但无真雷电设备，无法最终判定。
- 属"**待真雷电设备验证**"，不是"确认不可用"。

## 4. 后续验证方法（需硬件）

借到**真雷电设备**（原生 TB3/TB4，桥片为 Intel JHL 系列而非 Realtek）后：

```bash
# 插上设备后执行
system_profiler SPThunderboltDataType          # 应出现控制器/设备树
ioreg -l -w0 -p IOService -n TRP0@7 -r | grep -iE "IOPP|LinkStatus|device-id"
ioreg -l -w0 -p IOService -n TRP2@7,2 -r | grep -iE "IOPP|LinkStatus|device-id"
ioreg -l -w0 | grep -iE "AppleThunderboltNHI|IOThunderboltNHI"
```

判据：
- `SPThunderboltDataType` 出现设备树 + TRP 下冒出设备 + `LinkStatus` width>0 → **雷电通**。
- 仍 `No drivers are loaded` + TRP 下空 + width=0 → 固件未向 OS 暴露雷电隧道。此时软件层（SSDT/驱动）**无法凭空造出 ACPI 中不存在的 NHI**，可判定为固件限制、无解。

## 5. 相关影响

- 指纹/Apple Watch 方案中"雷电外置博通网卡补 AWDL"一项因此**仍不可行**（即便雷电通，还叠加 SMBIOS 身份与热插拔枚举问题）。见 [fingerprint-macos-diagnosis.md](fingerprint-macos-diagnosis.md) 第 6 节。
- 日常影响：接不了雷电显卡坞 / 雷电存储阵列 / 雷电菊花链显示器；USB-C 常规外设不受影响。
