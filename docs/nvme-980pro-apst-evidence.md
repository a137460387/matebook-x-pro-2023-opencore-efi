# Samsung 980 PRO 2TB — APST 能力取证（Windows / USB RTL9210 桥接）

- 取证时间：2026-12-03 20:26~20:40（本机 Windows，盘经 Realtek RTL9210 USB-NVMe 桥接，`USB\VID_0BDA&PID_9210`）
- 工具：smartctl 7.5（winget 安装），`-d sntrealtek`，设备路径 `F:`（卷路径可开；`pd2` / `/dev/sdc` 被 `Error=5` 拒绝）
- 型号/固件：Samsung SSD 980 PRO 2TB / **5B2QGXA7** / SN S69ENF0WB60267R / NVMe 1.3
- 原始 dump 留档：`C:\Users\luoguangyu\AppData\Local\Temp\980pro-identify-dump.txt`（`smartctl -r ioctl,3 -d sntrealtek -i F:`）

## 关键结论：硬件支持 APST

Identify Controller **byte 265 (APSTA) = 0x01**，bit0 = 1 → **Autonomous Power State Transition 支持**。

注：APSTA 是单字节，偏移 **265**（依据 smartmontools `include/smartmon/nvme.h` 的 `struct nvme_id_ctrl`：`avscc` 在 264、`apsta` 在 265、`wctemp` 在 266–267）。266–267 = 355（WCTEMP，单位 K），**不是** 16 位 APSTA，勿误读。

原始字节证据（Identify Controller hexdump，offset 0x100 行）：

```
100    17 00 07 03 16 0f 3f 04  01 01 63 01 66 01 00 00
       ^OACS ^ACL^AERL^FRMW^LPA ^ELPE^NPSS^AVSCC^APSTA ^WCTEMP
       0x0017  07   03   0x16  0x0f  63    4    0x01   0x01   355(0x0163)
```

解析脚本：`C:\Users\luoguangyu\AppData\Local\Temp\parse-980pro.py`（逐行正则取 hexdump，按结构体偏移取值）。

## 功耗状态表（NPSS=4，PS0~PS4）

| PS | flags | MaxPower | NOPS | ENLAT | EXLAT | 总延迟 |
|---|---|---|---|---|---|---|
| 0 | 0x00 | 8.4900W | 0 | 0us | 0us | 0us |
| 1 | 0x00 | 4.4800W | 0 | 0us | 200us | 200us |
| 2 | 0x00 | 3.1800W | 0 | 0us | 1000us | 1000us |
| 3 | 0x03 | 0.0400W | 1 | 2000us | 1200us | 3200us |
| 4 | 0x03 | 0.0050W | 1 | 500us | 9500us | 10000us |

- flags bit0 = 功率标度（1 → 0.0001W，0 → 0.01W），bit1 = NOPS（非操作态）。依据 smartmontools `src/nvmeprint.cpp:386` `format_power(..., ((ps.flags & 0x01) ? 1 : 2))`。
- **PS3 = 40mW、PS4 = 5mW，均为 NOPS=1 的非操作态** → 有真正的空闲低功耗档。注：内置 BIWIN 经 macOS 侧 Identify 实测**同样支持 APST**（NPSS=4、APSTA=1、PS3=25mW/PS4=3.5mW），原「BIWIN 无空闲档」结论已撤回，见 `xcpm-cstate-diagnosis.md` 第 10 节。
- PS3 总延迟 3.2ms、PS4 总延迟 10ms。Linux nvme 驱动默认 `default_ps_max_latency_us=100000`，两档都在允许范围内；**macOS IONVMeFamily 是否主动配置 APST 仍待验证**（这正是当前探索方向）。

## 取证限制（必须说明）

1. **RTL9210 桥接只放行 Get Log Page LID 0x00~0x06**。实测：0x07/0x08/0x09 返回 `unsupported field in scsi command`；**0x0A/0x0B/0x0C/0x0D/0xC0 返回 `badly formed scsi parameters`（sense key=5, asc=0, ascq=0）**。0x0C 即 APST Attributes 日志页，换 size（0x10/0x20/0x40/0x100/0x200/0x1000）均被拒。
   - smartctl 侧无过滤：`lib/scsinvme.cpp:434 sntrealtek_device::nvme_pass_through` 对 Get Log Page 只校验 NSID 与 size>0x200 截断，不限制 LID；CDB 为 `0xE4`，`cdb[4] = (uint8_t)in.cdw10`（只传 LID 低字节）。调试输出证实发出的命令正确：`opcode=0x02, nsid=0xffffffff, cdw10=0x003f000c`，而同样编码的 `cdw10=0x003f0002` 成功 → **拒绝发生在桥接固件侧**。
2. 因此**无法通过此 USB 桥接读取「APST 当前是否已启用」**（需 Get Features 0x0C 或 Log 0x0C，桥接均不支持；smartctl 的 `-g/-s` 只覆盖 ATA feature，不含 NVMe APSTE）。本文只能证明**硬件支持**。
3. 盘当前经 USB 连接，**USB 桥接本身会阻止 PCIe L1.2 / APST 生效**（UAS 保持链路活跃），此状态下测功耗无意义。
4. 要验证 macOS 下能否真进 PS3/PS4，必须把盘装进 M.2 插槽直连 PCIe，再在 macOS 侧取证。
5. 本次未读取内置 BIWIN 盘的 Identify 做同口径对比：Windows 下两块内置盘 BusType 显示 `RAID`（Intel VMD/RST），`smartctl -d nvme pd0` 返回 `IOCTL_STORAGE_QUERY_PROPERTY(NVMe) failed, Error=1117`，无法直通。BIWIN 侧现有证据仍来自 macOS ioreg（`CurrentPowerState=2/MaxPowerState=2`）。

## 下一步（macOS 侧，需直连 M.2）

```bash
# 1. 确认盘被识别为 NVMe 直连（非 USB）
system_profiler SPNVMeDataType

# 2. 读控制器电源状态与 Identify 相关属性
ioreg -rc IONVMeController -w0 | grep -iE "PowerState|APST|Identify"

# 3. 空闲时看封装 C-state 是否解锁（对照 patch 前后）
sudo powermetrics --samplers cpu_power -n 3 | grep -E "package power|C-state residency"
sysctl machdep.xcpm.deep_idle_count
```

判据：若换盘后封装 C-state 出现非 0 residency 且 `deep_idle_count > 0`，说明阻塞确在 NVMe 侧；若仍全 0%，则阻塞源不止 NVMe，需回到第 7 节继续查 LTR/其他设备。

**注意**：后续取证已证明内置 BIWIN 也支持 APST，问题是 NVMeFix 初始化未完成而非硬件不支持（第 10 节）。因此**优先修复 NVMeFix，换盘仅作对照实验**，不是必需路径。