# XCPM Package C-state 全 0% 诊断（i7-1360P / Raptor Lake-P）

- 机型：HUAWEI MateBook X Pro 2023，CPU `13th Gen Intel Core i7-1360P`（Raptor Lake-P，4P+8E）
- 系统：macOS Sequoia（Darwin 24.6.0，build 24H241），OpenCore
- 取证日期：2026-12-03
- 结论先行：**空闲功耗偏高（封装 ~7W）的根因是 `Cpuid1Data` 把 CPU 伪装成 `0xA5`（Comet Lake），导致 macOS XCPM 选中了一张把 C7/C7s/C8/C9/C10 共 5 档全部禁用的 C-state 表，封装深睡止步 C6。** 以下全部为内核静态反汇编 + 运行时实测交叉验证，可逐地址复核。

---

## 1. 现象（实测）

| 证据 | 值 | 来源 |
|---|---|---|
| Package C-state residency | C2~C10 全 **0.00%** | `powermetrics --samplers cpu_power`（插电/放电各两轮一致）|
| Core C-state | C6 正常（单核最高 96~99%）| 同上 |
| 空闲封装功耗 | 6.84 / 6.96 / 7.03 W | 同上 |
| 深度空闲次数 | `xcpm.deep_idle_count: 0`、`deep_idle_total_stats: n/a` | `sysctl machdep.xcpm` |
| XCPM 已启用 | `xcpm.mode: 1` | 同上 |
| 整机放电功率 | 稳态 ~15.5W（12.068V × 1.282A）| `ioreg AppleSmartBattery` |

要点：Core 能进 C6，但 **封装（Package）进不去任何深 C-state**，属封装级/链路阻塞，非单核问题，也非流氓进程（`top` 全部 POWER 0、CPU 90% idle）。

---

## 2. 根因：CPUID 伪装值决定了 C-state 表

### 2.1 伪装链

- `config.plist` → `Kernel/Emulate/Cpuid1Data = VQYKAAAAgAAAAAAAAAAAAA==`，解码 EAX = `0x000A0655` → DisplayFamily 6 / **DisplayModel 0xA5** / Stepping 5。
- `Cpuid1Mask` EAX = `0xFFFFFFFF`（整个 EAX 被替换）。
- 运行时 `sysctl machdep.cpu.model` = **165 (0xA5)**，伪装生效；`brand_string` 仍为真实 `i7-1360P`（未伪装）。
- 真实 Raptor Lake-P 的 CPUID model 为 `0xBA`(186)。

### 2.2 为什么偏偏是 0xA5（XCPM 跳转表边界）

内核 `_xcpm_bootstrap` 用一张跳转表把 CPUID model 映射到 XCPM 内部平台分类：

```
_xcpm_bootstrap  (xcpm_idle.c)
  r12d = cpuid_model
  r12d -= 0x3C
  cmpl $0x69, r12d          ; 索引上限 0x69(=105)
  ja   panic                ; 越界 → panic("Unsupported CPU model %d")  @0xffffff8000466744
  jmpq *jumptable[r12d]     ; base = 0xffffff800046e248
```

- `0xA5 − 0x3C = 0x69`，正好是跳转表允许的**最大索引**。
- `0xA6`(CML 移动) → 0x6A、真实 `0xBA`(RPL) → 索引越界 → **直接 panic**。

→ 在不打额外内核补丁的前提下，`0xA5` 是该表能接受的最高 model，这解释了历史上为何选它。

### 2.3 伪装值 → C-state 表（选表逻辑）

```
0xA5  (jumptable[105])  -> 0xffffff800046df92 :  movl $0x1000, _xcpm_cpu_model

_xcpm_monitor_init  @0xffffff8000466427 起：
  movl _xcpm_cpu_model, %ecx          ; = 0x1000
  ... 一串 cmpl/je 分派 ...
  cmpl $0x1000, %ecx ; je 0xffffff80004664ec
  0xffffff80004664ec:  leaq <tbl_0x1000>, %rax
  movq %rax, _xcpm_cstate_table       ; @0xffffff8000466501
```

- 选中的表：**`tbl_0x1000` @ `0xffffff8000c69460`**。
- 对照：`0x4E`(SKL-U)/`0x8E`(KBL-U) → `movl $0x200` → `tbl_0x200` @ `0xffffff8000c695a0`。

---

## 3. C-state 表对比（内核 `__DATA` 原始数据）

表项结构：每项 0x18 字节，`+0x00`=标识(f0)、`+0x04`=MWAIT hint(f4)、`+0x08`=**启用标志(flag)**、`+0x10`=target_residency(ns)。
启用标志消费点：`_xcpm_idle` @ `0xffffff8000465857`：`cmpl $0x0, 0x8(%rax)` —— **flag=0 的档被跳过，不进入**。

| C-state | MWAIT hint | tbl_0x1000（本机 0xA5） | tbl_0x200（KBL-U/SKL-U） |
|---|---|---|---|
| C10 | 0x60 | flag=**0**，res 2.60s | flag=1，res 2.60s |
| C9  | 0x50 | flag=**0**，res 1.00s* | flag=1，res 0.37s |
| C8  | 0x40 | flag=**0**，res 1.00s* | flag=1，res 0.265s |
| C7s | 0x33 | flag=**0**，res 1.00s* | flag=1，res 0.145s |
| C7  | 0x31 | flag=**0**，res 1.00s* | flag=1，res 0.115s |
| C6  | 0x20 | flag=1，res 0.10s | flag=1，res 0.10s |
| C3  | 0x10 | flag=1 | flag=1 |
| C1E | 0x01 | flag=1 | flag=1 |

\* 旁证：`tbl_0x1000` 里被禁用的 C7~C9 档 target_residency 被统一改写成 `0xF4240`(=1.0s) 这个中性占位值，而 `tbl_0x200` 保留了逐级递增的真实驻留门槛。说明 `tbl_0x1000` 是一张「浅睡」表，设计上就封顶 C6。

---

## 4. 实测交叉验证

静态表预测 ⟷ 运行时实测，**逐项吻合**：

| 预测（来自 tbl_0x1000） | 实测 |
|---|---|
| C6 保留（flag=1）| Core C6 residency 96~99% ✅ |
| C7~C10 禁用（flag=0）| Package C7~C10 全 0% ✅ |
| 封装无法深睡 | `deep_idle_count=0`、封装 7W ✅ |

---

## 5. 修复方向（待实机验证，非既成结论）

把 `Cpuid1Data` 的伪装 model 从 `0xA5` 改为 `0x8E`(KBL-U) 或 `0x4E`(SKL-U)，使 XCPM 改选 `tbl_0x200`（C7~C10 flag 全=1）。

- **必要但未必充分**：开表只是放开「核心/封装可进入深 C-state」的软件门槛；封装能否真正进 C8/C10 还取决于设备侧阻塞（蓝牙/USB 接收器/iGPU RC6/NVMe 的 LTR/DPOF），参考上游 `labrouss/S0ixStandby#7`「NVMe is the floor」。预期收益可能是部分的（核心进 C7、封装改善但未必到 C10）。
- **连带影响**：`0x8E/0x4E` 会改变 XCPM 的 pstate/频率处理路径，需实机观察频率与流畅度。
- **风险**：伪装 model 属引导关键项，错误配置可致启动 panic。务必先备份、留恢复介质、可随时回滚。

### 复核方法（命令）

```bash
# 选表相关符号与跳转表
nm /System/Library/Kernels/kernel | grep -iE 'xcpm_cstate_table|xcpm_cpu_model'
otool -tV /System/Library/Kernels/kernel | grep -nE '_xcpm_cstate_table|_xcpm_cpu_model|_hsw_cstate_table'
# 运行时现象
sudo powermetrics --samplers cpu_power -n 1 | grep -E 'package power|C-state residency'
sysctl machdep.xcpm.deep_idle_count machdep.cpu.model
```

---

## 6. 实验记录：Cpuid1Data 改 0x8E（KBL-U）——已验证失败

- 日期：2026-12-03
- 改动：`Cpuid1Data` EAX `0x000A0655`(0xA5) → `0x000806EA`(0x8E)，mask 不变
- 数据来源：**实机实测由用户在物理机上执行并回传**（文档作者未独立复现，无法重启该机）

实测结果：

| 状态 | 0xA5（原） | 0x8E（新） |
|---|---|---|
| machdep.cpu.model | 165 | 142 ✓生效 |
| 插电封装功耗 | 7.03W | 24.75W（暴涨）|
| 放电封装功耗 | ~7W | 8~9W（略高）|
| Package C-state | 全 0% | 仍全 0% |
| deep_idle_count | 0 | 0 |

结论：

- 伪装生效（model 142 确认），但 C-state 表未改善（Package 仍全 0%）。
- 频率管理不兼容：插电封装功耗暴涨约 3.5 倍（7→24.75W），放电也略差。
- **0x8E 方案不可行，已回滚到 0xA5。**

原因分析（部分为推断，已标注）：

- 实测事实：换表（tbl_0x200，C7~C10 flag=1）后 Package C-state 仍 0% → 印证第 5 节「开表是必要非充分」，封装深睡仍被设备侧阻塞（NVMe/USB/蓝牙 LTR）。
- 推断（未逐项反汇编坐实）：KBL pstate/HWP 路径不适配 RPL，导致频率管理恶化、插电功耗暴涨。
- 结论性判断：**改 `Cpuid1Data` 不是解决本机 C-state 问题的有效路径**；真正瓶颈在设备侧 LTR/DPOF 阻塞，需逐设备排查，超出 XCPM 选表范畴。

---

## 7. 设备侧阻塞诊断（2026-12-03）

> 数据来源：ioreg/powermetrics 由文档作者只读采集；**「拔 USB LAN 后重测」一步由用户在物理机执行并回传**（作者无法插拔设备/重启该机）。

### 已坐实的阻塞源

| 设备 | 状态 | 判断 |
|---|---|---|
| NVMe（BIWIN X570 PRO） | `CurrentPowerState=2/MaxPowerState=2`，无 APST 空闲档 | 硬地板：PCIe 链路进不了 L1.2，封装深睡被顶住 |
| USB XHCI #2（挂 Realtek LAN + Camera） | `kPowerStateOn 100%`，从未 suspend | 第二阻塞源 |
| USB XHCI #1 | `kPowerStateSuspended 99%` | 正常（对照组）|
| IGPU | Utilization 0% | 非阻塞源 |

### 拔 USB LAN 验证（用户实测回传）

拔掉 Realtek USB LAN 后重测：Package C-state 仍全 0%。
结论：USB LAN 不是主因，NVMe 是硬地板。

### 最终结论

C-state 全 0% 的根因是两层叠加：

1. XCPM 表禁用 C7~C10（CPUID 伪装 0xA5 → tbl_0x1000），见第 2~4 节（内核静态反汇编坐实）。
2. NVMe 无 APST 空闲档 → PCIe 链路无法进 L1.2 → 封装深睡硬地板（ioreg 实测 + 用户拔 LAN 实验佐证）。

两者均无安全软件修复路径：

- 改 `Cpuid1Data` 到 0x8E 已验证失败（功耗恶化，见第 6 节）。
- NVMe APST 需换有 macOS 原生支持的盘（硬件更换）。
- 直接 patch 内核 C-state 表风险高，且 NVMe 仍顶住，收益被硬地板封顶。

**接受现状**：续航 ~3h（电池健康 78% + 封装空闲 7W + 整机空闲 15.5W）。

> 待验证边界：「LTR 阻塞」为从 D-state/suspend 占比反推的推断，非直接读取 PCIe LTR capability 寄存器（macOS 用户态工具不暴露该寄存器原值）。

---

## 8. 封装级 idle 决策路径深度逆向（2026-12-03 第二轮）

> 全部为本机 `otool -tV /System/Library/Kernels/kernel` 静态反汇编（build 24H241，x86_64），地址可逐一复核。XCPM 实现闭源：公开 XNU `osfmk/i386/` 只有转发壳 `pmCPU.c`（`machine_idle → pmDispatch->MachineIdle`），真正决策在注册进来的闭源 kext，其内嵌源路径字符串为 `.../xnu/osfmk/x86_64/xcpm/xcpm_idle.c`（AppleInternal 私有树）。

### 8.1 两条 idle 路径（符号已定位）

| 函数 | 地址 | 角色 | 深睡指令 |
|---|---|---|---|
| `_xcpm_idle` | `0xffffff8000465070` | 每个逻辑核的常规 idle | `monitor`/`mwait`（行 `0x4652c3`/`0x4652d5`）|
| `_xcpm_cpu_halt` | `0xffffff8000465670` | **BSP 全核空闲后进封装深睡** | `cli;hlt`（行 `0x46588a`、`0x465ab0`）|

- `_xcpm_idle` 内**无任何设备/LTR/DPOF 检查**：扫 `_xcpm_cstate_table` 跳过 flag=0 档（行 `0x46520d` `cmpl $0x0,-0x8(%rdi)`）→ 选最深 enabled 档 → MWAIT。这解释了为何「只换 C-state 表」无法让封装进深睡——封装深睡根本不在这个函数里。
- `_xcpm_active_proc`（`0xdc...`）是全核空闲计数：`_xcpm_idle` 行 `0x465253` `lock xadd -1`，归零时 `_xcpm_accumulate_pstate_ctrs`；出 idle 行 `0x4652e7` `lock xadd +1`，`testl` 判是否最后一个唤醒者并取 `_xcpm_pkg` ticket 锁更新 `_xcpm_last_pstate_time`。这就是「所有核心同时空闲」判断点。

### 8.2 封装深睡进入条件（`_xcpm_cpu_halt`，逐条坐实）

1. **deep-idle flag 门**（行 `0x465850`-`0x46585b`）：读 `_xcpm_cstate_table[0]` 的 `+0x8`(flag)，=0 则跳过深睡直接 MWAIT。
2. **18 档逐级扫描**（行 `0x4658b6`-`0x4659d3`）：以 0x18 步进扫 flag，选最深 enabled 档的 MWAIT hint。tbl_0x1000 的 C7~C10 flag=0 在此被跳过 → 封顶 C6。
3. **设备侧阻塞的真正落点 = `requireMaxBusStall()` / `requireMaxInterruptDelay()`**（行 `0x4657b8`-`0x4657e6`、panic 在 `0x465d9a`/`0x465dc3`）：
   - 若 `_debug_boot_arg` 开启且 bus-stall 容忍 `< 0x4C4B3E`(≈5ms) 或 int-delay `< 0x7FFFFFFE` → **直接 panic**：
     `"Deep idle: %s asserted requireMaxBusStall() of %llu ns remains active, potentially inhibiting deep c-states"`（`xcpm_idle.c:560`）
     `"...requireMaxInterruptDelay()..."`（`xcpm_idle.c:563`）
   - 非 debug 内核则不 panic，走 `_xcpm_restore_mbd` 放行。
   - **结论**：macOS 封装深睡的设备阀门是 **max bus stall / max interrupt delay**（经 `setMaxBusDelay`/MSR 0x620 UNCORE_RATIO_LIMIT），**不是直接读 PCIe LTR 寄存器**。修正第 7 节「LTR 阻塞」措辞——阻塞是真的，但 macOS 侧表达为 maxbusdelay 机制。
4. **进入动作**：解锁外设门控 `_lpss_uart_enable` → `cli;hlt` → 唤醒后 `_xcpm_deep_idle_count++`（行 `0x465b36`，对应 `sysctl machdep.xcpm.deep_idle_count`）、重算 MSR 0x3F8/3F9/3FA/3FE/60D（Core/Pkg C-state residency 计数器）差值。

### 8.3 本机运行时实测（关键反转）

```
machdep.xcpm.maxbusdelay: 4294967295   # 0xFFFFFFFF = 无驱动 assert 总线延迟上限，阀门全开
machdep.xcpm.maxintdelay: 0
machdep.xcpm.mbd_applications: 14 / mbd_relaxations: 14   # 相等=当前放松态
machdep.xcpm.lpm_enabled: 0            # low-power mode 关
machdep.xcpm.deep_idle_count: 0        # BSP 从未进过封装深睡
machdep.xcpm.io_cst_control_enabled: 1
```

→ 当前 `maxbusdelay` 全开，说明封装进不去深睡**不是** maxbusdelay 在顶（第 2.2 节的 flag=0 才是软件主因）；但即便改表放开 flag，NVMe 无 APST（第 7 节硬地板）仍会阻止链路进 L1.2。两层独立。

### 8.4 `_xcpm_cpu_model` 32 处引用分类（坐实「20+ 处」）

| 函数 | 次数 | 用途 |
|---|---|---|
| `_xcpm_bootstrap` | 11 | **写入**：CPUID model→平台位标志（见下）|
| `_xcpm_init` | 6 | HWP/pstate 初始化分支（MSR 0x1AA 等）|
| `_xcpm_perf_bias_set` | 3 | EPB/EPP（MSR 0x1B0 IA32_ENERGY_PERF_BIAS）|
| `_xcpm_dvfs_configure` | 2 | 频率/turbo 配置（MSR 0x199/0x1AD/0x198）|
| `_xcpm_cpu_control` | 2 | sysctl 控制路径 |
| `_xcpm_monitor_init` / `_xcpm_dvfs_start` / `_xcpm_apply_mbd` / `_xcpm_restore_mbd` / `_xcpm_set_max_bus_delay` / `_xcpm_set_eet_floor` / `_xcpm_early_init` / `_xcpm_cpu_model_get` | 各 1~2 | 选表 / DVFS / 封装钳制 |

`_xcpm_cpu_model` 是**位标志不是枚举**：各函数用 `cmpl $0x1ff`（新/旧架构分界）、`$0x3f`、`$0x3fff`、`$0x4000` 分组。0xA5→`0x1000`、0x8E/0x4E→`0x200`，两者都 >0x1ff（同属 HWP 组），但在 `_xcpm_dvfs_configure`/`_xcpm_set_max_bus_delay` 内走不同子路径（如 set_max_bus_delay 的动态 uncore 钳制仅 `0x200`/`0x2000` 启用，`0x1000` 不启用）——这是 0x8E 插电功耗 7→24.75W 暴涨的机器码级分叉点（具体 turbo ratio 值差异未逐条展开，待验证）。

### 8.5 可 patch 点评估（只读分析，均未实施）

| 目标 | patch 点 | 证据 | 风险 |
|---|---|---|---|
| 放开 C7~C10 flag | tbl_0x1000 flag 字节：文件偏移 **`0xA69468`(C10)/`0xA69480`(C9)/`0xA69498`(C8)/`0xA694B0`(C7s)/`0xA694C8`(C7)**，`00→01` | `xxd` 实证字节；表在 `__DATA` 可写段（vmaddr 0xc00000，非 __DATA_CONST）| 低（仅放开软件门）；但 NVMe 硬地板仍在，预期封装仍难进 C8+ |
| 让 0xBA(真 RPL) 不 panic | `_xcpm_bootstrap` 跳转表 `0xffffff800046e248`（106 项，每项 4B 相对偏移），上限 `cmpl $0x69`（行 `0x46de15`）| `0xBA−0x3C=0x7E>0x69`→panic | 高：需扩表并指向合适分类，错误即启动 panic |
| 绕过 deep-idle panic | 不适用 | panic 仅 `_debug_boot_arg` 开启时触发 | 生产内核默认不 panic，无需绕 |

- **无 boot-arg/sysctl 能直接放开 C-state 表**：`machdep.xcpm.*` 全是运行时 plimit/epp/thermal 调参，无「启用 C8/C10 档」开关；`maxbusdelay` 可写但本机已全开，改它无意义。
- **直接 patch kernel 字节**需关 SIP + 签名，且每次系统更新失效；收益被 NVMe 硬地板封顶，不建议。

### 附：上游对口

- `b00t0x/WhateverXe#227`：RPL-U 同现象「~7W package power at nominal idle, 0% package C-state residency, cores only briefly in C6」，归因 XCPM idle table 禁用深档；被判 out-of-scope，建议做成 CpuTopologyRebuild opt-in（未实现）。
- `labrouss/S0ixStandby#7`：同代机 Linux s2idle 可达 PC10 ~95% / 0.78W，佐证是 macOS 驱动层限制、非硬件。

## 9. OpenCore 内存 Patch 实验（2026-12-03）——已验证有效

方式：OpenCore Kernel→Patch 内存补丁（不改磁盘内核），Find/Replace 精确改 tbl_0x1000 的 C7~C10 flag 字节 00→01。

实测结果（用户实机回传）：

| 指标 | Patch 前 | Patch 后 |
|---|---|---|
| 核心 C-state | 只到 C6 | C7 25.65% ✅ |
| 封装 C-state | 全 0% | 仍全 0%（NVMe 硬地板） |
| 插电封装功耗 | 7.03W | 6.51~6.79W |
| 放电封装功耗 | ~7W | 6.14~6.16W（-0.85W） |
| deep_idle_count | 0 | 0 |
| 续航估算 | ~3.1h | ~3.3h（+12min） |

结论：

- Patch 生效：核心能进 C7，放电省 0.85W
- 封装仍被 NVMe 无 APST 顶住，收益被硬地板封顶
- 无副作用，保留 patch
- 每次系统更新需重新确认 Find 匹配（内核版本变化可能偏移）

配置位置：`efi-sequoia/EFI/OC/config.plist` → Kernel→Patch
回滚备份：`config.plist.bak-pre-cstate-patch`
