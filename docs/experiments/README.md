# 触屏 GpioInt pin 修正实验（0x00F1 → 0x0151）

依据：原厂 DSDT 的 `GNUM(0x090E0011)` 计算结果 = `GPCL[14][8] + 0x11 = 0x0140 + 0x11 = 337 = 0x151`。
原 SSDT-TPL1 手写 pin 0xF1（241）与该值不符，导致 macOS VoodooI2C 中断模式触屏无数据通知。

本目录文件：
- `SSDT-TPL1-pin0151.dsl`：修正版 ASL 源码（仅 2 处 pin 改动）
- `SSDT-TPL1-pin0151.aml`：iasl 编译产物（456 字节，与原版差 8 字节）

验证方法：用本文件覆盖 ESP 的 `EFI/OC/ACPI/SSDT-TPL1.aml`（先备份原版），
删除 `DeviceProperties → PciRoot(0x0)/Pci(0x15,0x1)` 的 `force-polling` 属性，
重启后检查触屏中断模式是否工作。
