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
>
> **⚠️ 本节 NVMe 结论已于 2026-12-03 第三轮取证撤回，见第 10 节。** 原文保留供追溯，但「BIWIN 无 APST 空闲档」「只能换盘」均被 Identify Controller 实测否定。

### 已坐实的阻塞源（NVMe 行已作废）

| 设备 | 状态 | 判断 |
|---|---|---|
| ~~NVMe（BIWIN X570 PRO）~~ | ~~`CurrentPowerState=2/MaxPowerState=2`，无 APST 空闲档~~ | **作废**：`IOPowerManagement=2` 是 IOService 电源档，不是 NVMe PS；IOReport 的 `OFF/PAUSE/ACTIVE` 也不是 PS0–PS31。实测 NPSS=4、APSTA=1、PS3/PS4 为非工作档（第 10 节）|
| USB XHCI #2（挂 Realtek LAN + Camera） | `kPowerStateOn 100%`，从未 suspend | 第二阻塞源 |
| USB XHCI #1 | `kPowerStateSuspended 99%` | 正常（对照组）|
| IGPU | Utilization 0% | 非阻塞源 |

### 拔 USB LAN 验证（用户实测回传）

拔掉 Realtek USB LAN 后重测：Package C-state 仍全 0%。
结论：USB LAN 不是主因。~~NVMe 是硬地板~~ → **NVMe 仍是嫌疑，但机制改为「APST 未被配置」而非「硬件无空闲档」**（第 10 节）。

### 最终结论（已修正）

C-state 全 0% 的根因是两层叠加：

1. XCPM 表禁用 C7~C10（CPUID 伪装 0xA5 → tbl_0x1000），见第 2~4 节（内核静态反汇编坐实）。**已由第 9 节内存 patch 解除，核心进 C7。**
2. ~~NVMe 无 APST 空闲档~~ → **NVMe 支持 APST 但当前未被启用**：NVMeFix 1.1.4 已加载却未发布 `apst`/`quirks` 键，初始化未完成（第 10 节）。PCIe 链路因此进不了 L1.2，封装深睡仍被顶住。

修复路径（原「均无安全软件修复路径」作废）：

- 改 `Cpuid1Data` 到 0x8E 已验证失败（功耗恶化，见第 6 节）。
- ~~NVMe APST 需换有 macOS 原生支持的盘（硬件更换）~~ → **无需换盘**，修复 NVMeFix 初始化即可（第 10 节）。
- 直接 patch 内核 C-state 表风险高 → 已用 OpenCore 内存 patch 替代（第 9 节，不改磁盘内核）。

**接受现状**：续航 ~3h（电池健康 78% + 封装空闲 7W + 整机空闲 15.5W）。**此为本轮取证前的状态，NVMeFix 修复后有望改善。**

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

→ 当前 `maxbusdelay` 全开，说明封装进不去深睡**不是** maxbusdelay 在顶（第 2.2 节的 flag=0 才是软件主因）；但即便改表放开 flag，NVMe APST 未被配置（第 10 节，原「无空闲档」归因已撤回）仍会阻止链路进 L1.2。两层独立。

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
| 放开 C7~C10 flag | tbl_0x1000 flag 字节：文件偏移 **`0xA69468`(C10)/`0xA69480`(C9)/`0xA69498`(C8)/`0xA694B0`(C7s)/`0xA694C8`(C7)**，`00→01` | `xxd` 实证字节；表在 `__DATA` 可写段（vmaddr 0xc00000，非 __DATA_CONST）| 低（仅放开软件门）；但 NVMe APST 未启用（第 10 节），预期封装仍难进 C8+ |
| 让 0xBA(真 RPL) 不 panic | `_xcpm_bootstrap` 跳转表 `0xffffff800046e248`（106 项，每项 4B 相对偏移），上限 `cmpl $0x69`（行 `0x46de15`）| `0xBA−0x3C=0x7E>0x69`→panic | 高：需扩表并指向合适分类，错误即启动 panic |
| 绕过 deep-idle panic | 不适用 | panic 仅 `_debug_boot_arg` 开启时触发 | 生产内核默认不 panic，无需绕 |

- **无 boot-arg/sysctl 能直接放开 C-state 表**：`machdep.xcpm.*` 全是运行时 plimit/epp/thermal 调参，无「启用 C8/C10 档」开关；`maxbusdelay` 可写但本机已全开，改它无意义。
- **直接 patch kernel 字节**需关 SIP + 签名，且每次系统更新失效；收益被 NVMe APST 未启用封顶（第 10 节），不建议。

### 附：上游对口

- `b00t0x/WhateverXe#227`：RPL-U 同现象「~7W package power at nominal idle, 0% package C-state residency, cores only briefly in C6」，归因 XCPM idle table 禁用深档；被判 out-of-scope，建议做成 CpuTopologyRebuild opt-in（未实现）。
- `labrouss/S0ixStandby#7`：同代机 Linux s2idle 可达 PC10 ~95% / 0.78W，佐证是 macOS 驱动层限制、非硬件。

## 9. OpenCore 内存 Patch 实验（2026-12-03）——已验证有效

方式：OpenCore Kernel→Patch 内存补丁（不改磁盘内核），Find/Replace 精确改 tbl_0x1000 的 C7~C10 flag 字节 00→01。

实测结果（用户实机回传）：

| 指标 | Patch 前 | Patch 后 |
|---|---|---|
| 核心 C-state | 只到 C6 | C7 25.65% ✅ |
| 封装 C-state | 全 0% | 仍全 0%（NVMe APST 未启用，见第 10 节） |
| 插电封装功耗 | 7.03W | 6.51~6.79W |
| 放电封装功耗 | ~7W | 6.14~6.16W（-0.85W） |
| deep_idle_count | 0 | 0 |
| 续航估算 | ~3.1h | ~3.3h（+12min） |

结论：

- Patch 生效：核心能进 C7，放电省 0.85W
- 封装仍全 0%（当时归因「NVMe 无 APST」，**该归因已撤回，见第 10 节**）
- 无副作用，保留 patch
- 每次系统更新需重新确认 Find 匹配（内核版本变化可能偏移）

配置位置：`efi-sequoia/EFI/OC/config.plist` → Kernel→Patch
回滚备份：`config.plist.bak-pre-cstate-patch`

---

## 10. NVMe APST 取证：撤回「硬盘不支持/只能换盘」（2026-12-03 第三轮）

> 数据来源：macOS 侧只读采集（`GetIdentifyData` 公开 SMART 接口，只发 Identify，不发 Set Features）+ 上游源码静态核对。仓库 EFI 未改动。

### 10.1 实测 Identify Controller（内置盘）

| 字段 | 结果 |
|---|---|
| 型号/固件 | BIWIN X570 PRO 4TB / FWX1223A |
| `NPSS` | 4（支持 PS0–PS4，共 5 档）|
| `APSTA` | `0x01` → **支持自主电源状态转换（APST）** |
| PS3 | 非工作档，0.025W，进入 5ms、退出 2.5ms（往返 7.5ms）|
| PS4 | 非工作档，0.0035W，进入 5ms、退出 35ms（往返 40ms）|

两档往返延迟均低于 Linux/NVMeFix 默认阈值 `100000us`(100ms)。

**结论：排除「硬盘真不支持 APST」，排除「必须换盘」。** 第 7 节原判断的证据缺陷：
- `IOPowerManagement CurrentPowerState=2/MaxPowerState=2` 是 **IOService 电源档**，不是 NVMe PS0–PS31；
- IOReport 读出的 `OFF/PAUSE/ACTIVE`（当前 ACTIVE、进入次数 1）是 **IOService 电源状态名**，同样不是 NVMe PS；
- 两者都不能推出「无 APST 空闲档」。本轮用 Identify PSD 直接补强。

### 10.2 对照 Linux 与 NVMeFix 源码

- Linux [`drivers/nvme/host/core.c:2972-3070`](https://github.com/torvalds/linux/blob/d06ce6f1eb5eeffd4ebcfde345dc34a98131d106/drivers/nvme/host/core.c#L2972-L3070)：按 `APSTA` + 非工作档 + 延迟生成 APST 表，写 Feature `0x0C`。
- NVMeFix [`nvme_apst.cpp:24-150`](https://github.com/acidanthera/NVMeFix/blob/48622207fb2bd4e2132013eacfcea70b726189ba/NVMeFix/nvme_apst.cpp#L24-L150)：同机制，`enableAPST()` 末尾必然 `entry.controller->setProperty("apst", entry.apste)`（第 49 行）；`quirks` 键在 `NVMeFix.cpp:288` 发布，位于 Identify 成功之后。
- `apstAllowed()` = `!(quirks & NVME_QUIRK_NO_APST) && ps_max_latency_us > 0`，默认 `ps_max_latency_us = 100000`。
- quirks 黑名单核对（`nvme_quirks.cpp`）：`NO_APST` 仅命中 Toshiba THNSF5256GPUK(0x1179) 与 Samsung 960 EVO + ASUS PRIME B350M-A/Z370-A 组合；**BIWIN 不在任何 quirk 表中** → 不是被黑名单禁用。

### 10.3 本机异常点：NVMeFix 已加载但初始化未完成

- `org.acidanthera.NVMeFix 1.1.4` 已加载（`kmutil showloaded`），但控制器上 **`apst`、`quirks` 键均不存在**。
- 按源码，`quirks` 在 Identify 成功后立即发布、`apst` 在 `enableAPST()` 末尾无条件发布；两键都缺 → **执行流在到达这两处之前就返回了**。
- 可能断点（`NVMeFix.cpp`）：`solveSymbols()` 失败（第 53/94 行，含 `PM.solveSymbols` 的 vtable `__ZTV16IONVMeController` slot 249 routeVirtual）、`Ignoring Apple controller`(223)、`identify()` 失败(270-273)、`ctrl` 缓冲为空(276-281)。
- 静态核对：所需函数符号与 vtable 目标在 IONVMeFamily 中**仍存在**，不能归因于「函数被删」；更可能是**结构偏移/指令模式匹配失败**（`fromFunc` 的 opcode/offset 模式）或内部 Identify 失败。**具体原因尚未坐实。**
- 现用二进制为 **RELEASE 构建**：`Failed to solve symbols`、`Configuring APST`、`APST status`、`Publishing %u states` 等 DBGLOG 字符串**均不存在于二进制中**（已逐串计数核对），故 RELEASE 下无法从日志定位断点。
- 未找到原生 APST boot-arg/sysctl；NVMeFix 无单独「强制 APST」开关，`ps-max-latency-us` 只调阈值（默认已足够）。

### 10.4 取证边界

- 公开 SMART 接口只能读 Identify，**不能读 Feature `0x0C`**，故固件内 APST 实际开关值仍未验证。
- 「NVMe 顶住封装深睡」仍是**推断**（基于拔 LAN 后 C-state 仍 0% + APST 未配置），未直接读取 PCIe LTR/L1.2 寄存器。

### 10.5 唯一下一步

换 **DEBUG 版 NVMeFix** + boot-arg `-nvmefdbg`，重启后抓日志中的：
- `Failed to solve symbols` → 符号/模式匹配问题
- `Failed to identify controller` / `issueIdentifyCommand failed` → Identify 路径问题
- `Configuring APST` / `APST status %d` → 已走到 APST 配置

即可定位初始化断点。注意：上游最新 **release 是 1.1.3**（2025-07-07），本机 1.1.4 来自 master `4862220`（Bump version，2025-07-13）之后的构建；DEBUG 包需取对应 commit 的构建或自行编译，**不能直接拿 1.1.3 DEBUG 覆盖 1.1.4**（版本/常量可能不一致）。

### 10.6 旁证：Samsung 980 PRO 同样支持 APST

外接 980 PRO 2TB（FW 5B2QGXA7）经 RTL9210 USB 桥接取证：APSTA byte265=`0x01`，PS3=40mW、PS4=5mW（均 NOPS=1）。详见 [nvme-980pro-apst-evidence.md](nvme-980pro-apst-evidence.md)。该盘可作为「换盘对照实验」素材，但**当前证据表明无需换盘**。

---

## 11. NVMeFix DEBUG 实证：APST 可启用、ASPM 本已开启，封装深睡仍不解锁（2026-12-03 第四轮）

> 数据来源：NVMeFix 1.1.4 DEBUG（`dortania/build-repo` 标签 `NVMeFix-4862220`，sha256 `29616506…d945`）+ `-nvmefdbg`，LaunchDaemon 启动早期落盘 `dmesg`。用户手动重启，本文作者不执行重启。

### 11.1 取证过程中的通道结论（供后续复用）

- `log show` 抓不到任何 Lilu 插件日志（连正常工作的 VirtualSMC/AppleALC 也没有），**不能用作 Lilu 插件判据**。
- `dmesg` 有效，但 `kern.msgbuf` 固定 **131072**；boot-arg `msgbuf=1048576` 写进 `kern.bootargs` 也**不被采纳**（实测 `sysctl kern.msgbuf` 不变）。
- `-v` 的 XNU 刷屏会在 **9.5 秒内**覆盖整个缓冲区；去掉 `-v` 后才能留住启动早期日志。
- 最终可用方案：LaunchDaemon `RunAtLoad` 执行 `/sbin/dmesg > /var/log/nvmef-boot-dmesg.log`（+25s 二次采样）。

### 11.2 静态核对全部正常，「模式失配」判断被证伪

| 检查项 | 结果 |
|---|---|
| `GetStatus` → `mov eax,[rdi+0xA8]` | 匹配 |
| `GetOpcode` → `movzx eax,[rdi+0x120]` | **匹配**：`fromFunc` 按 `opcode/modrm_reg/modrm_rm/rex_b` 语义比较并读出偏移（`NVMeFixPlugin.hpp:186-217`），偏移从 0x10A 变为 0x120 不影响 |
| `IssueIdentifyCommandNew` → `mov [r14+0xC0],r15`（`4d 89 be c0…`） | **匹配**：Sonoma+ 分支期望的正是 `rm=14`(r14)，不是旧式 `mov [r12+0xC0],r15` |
| `__ZTV16IONVMeController` 第 249 槽 | 仍是 `IOService::activityTickle`，无位移；`__ZTV` 符号即 address point，**不能再 +16** |

### 11.3 DEBUG 运行日志：APST 成功启用

```text
NVMeFix  nvmef: @ (DBG) handleControllers for 1 controllers
NVMeFix  nvmef: @ (DBG) Identified model BIWIN X570 PRO 4TB (vid 0x1dee)
NVMeFix   apst: @ (DBG) APST status 0
NVMeFix   apst: @ (DBG) Configuring APST
NVMeFix   apst: @ (DBG) APST enabled: max PS = 4, max round-trip latency = 40000us
NVMeFix   apst: @ (DBG) APST status 1
```

`ioreg -rc IONVMeController` 随之出现 `apst = Yes`、`quirks = 0`（vid 0x1dee / did 0x2508，quirks 无黑名单命中）。

**注意间歇性**：此前带 `-v` 的一次启动中，`matchingNotificationHandler` 执行 11 次而 `handleControllers` 一次未跑（`solvedSymbols` 未置位）；去掉 `-v` 后同一份 DEBUG kext 完整跑通。目前**只能记录现象，不能断言 `-v` 是原因**，也未证明 RELEASE 版存在同样问题。

### 11.4 `-nvmefaspm` 实测：链路本已开启 L1

```text
NVMeFix nvmef: @ (DBG) Activating ASPM on PEGP, currently 0
NVMeFix nvmef: @ (DBG) ASPM transition on PEGP from 42 to 42
NVMeFix nvmef: @ (DBG) ASPM transition on PEG0 from 42 to 42
```

`0x42` 的 bit1 = L1 Entry Enabled → **PCIe 链路 L1 本来就开着**，强制 ASPM 无可改项。

### 11.5 结论：撤回「NVMe 是封装深睡硬地板」

APST 启用 + ASPM L1 已开后，放电静置 2 分钟实测：

| 指标 | APST 前（仅 C-state patch） | APST+ASPM 后 |
|---|---|---|
| 封装功耗 | 6.14~6.16W；另一次 6.43W | 6.00 / 6.88 / 6.74W |
| 封装 C-state C7–C10 | 全 0% | **仍全 0%** |
| `deep_idle_count` | 0 | **0** |
| 整机功耗 | ~15.5W（插 USB LAN，口径不同） | 11.79W / 11.17W（电池 85~91%，不可直接归因） |

**NVMe 不是封装深睡的阻塞点。** 第 7 节的「NVMe 硬地板」归因至此正式撤回（第 10 节已撤回「硬件不支持」，本节撤回「设备侧阻塞」）。封装级 idle 的门槛应在别处：XCPM 对伪装平台 `0xA5` 的封装级策略、USB XHCI #2 持续 `kPowerStateOn`（挂 Camera，拔 LAN 已排除）、iGPU RC6 等，需另行取证。

### 11.6 待办

- 恢复 RELEASE kext 后验证 `apst` 是否仍发布，以确认 RELEASE 是否也有间歇性初始化问题。
- 封装级 idle 门槛另行立项，不再从 NVMe 方向投入。

---

## 12. NVMeFix 间歇性初始化：与 `-v` 相关，定稿配置（2026-12-03 第五轮）

### 12.1 三次对照启动（同一台机器、同一天）

| 启动 | 构建 | `-v` | 结果 |
|---|---|---|---|
| 21:16 | DEBUG 1.1.4 | 有 | 失败：`matchingNotificationHandler` 11 次，`handleControllers` 0 次 |
| 23:03 | DEBUG 1.1.4 | 无 | 成功：`APST status 0 → Configuring APST → APST status 1` |
| 23:4x | RELEASE 1.1.4 | 有 | 失败：无 `apst`/`quirks` 属性，UUID `BDF0CF20…` 确为 RELEASE |
| 随后 | RELEASE 1.1.4 | 无 | 成功：`apst = Yes`、`quirks = 0` |

**结论：间歇性初始化失败，与 `-v` 呈相关（带 `-v` 两次失败、不带两次成功），因果未证明。** 既不是「RELEASE 稳定失败」，也没有证据表明长期保留 DEBUG 能消除间歇性。

### 12.2 定稿配置（已写入 efi-sequoia config，v2.13.1）

```text
debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt ctrsmt=full -vi2c-force-polling -nvmefaspm
```

- **日常不带 `-v`**。需要排障时临时加回，接受该次启动 NVMeFix 可能不初始化。
- 保留 `-nvmefaspm`：实测链路本已 L1（`0x42`），该参数无副作用。
- kext 用 **RELEASE**（`d32c7432…a4d6`），DEBUG 仅取证时使用。
- 自检方法：某次启动后若怀疑 NVMeFix 未初始化，跑 `ioreg -rc IONVMeController -w0 | grep -iE "apst|quirks"`；两键缺失即未初始化，重启一次通常可恢复。
- efi-tahoe 未改动（未实机验证）。

---

## 13. 封装 C-state 线收束：Linux 原始计数器证明差距被高估（2026-12-04）

### 13.1 三系统功耗对照（放电、空闲、各自默认/平衡策略）

| 系统 | 整机放电功耗 | 封装深睡证据 |
|---|---|---|
| Linux balanced | 7.69W | turbostat `Pkg%pc8≈81%`（推导值）|
| Linux performance | 8.17W | `Pkg%pc8≈82.5%`；Uncore 4400MHz、EPB=0 |
| macOS 15.8.3 | 11.79W | powermetrics C8=0%（直接读 MSR 0x630）|
| Windows 平衡 | 15.74W | 未测 |

### 13.2 Linux 原始 MSR 取证（决定性）

```text
rdmsr 0x630（PKG_C8_RESIDENCY）10 秒增量：0x1bab84c8 ≈ 464M 周期
TSC 2.611GHz → 驻留 ≈ 0.178s / 10s ≈ **1.78%**
0x631 / 0x632（C9/C10）恒 0 → RPL-P 最高只到 C8
MSR_PKG_CST_CONFIG_CONTROL = 0x74008008（locked，pkg-cstate-limit=8 unlimited）
```

**turbostat 的 `Pkg%pc8≈81%` 是多 MSR 组合的推导值，不是直接读 0x630。** Linux 真实 C8 驻留只有约 1.78%，与 macOS powermetrics 的 0% 属同一量级（均接近零）。此前「Linux 能大量进 C8 而 macOS 完全不能」的对比口径不成立。

### 13.3 macOS 侧逆向结论（第四轮，只读）

- 普通空闲走 `_machine_idle → _xcpm_idle`（MWAIT）；`_xcpm_cpu_halt` 仅用于 **系统睡眠/CPU 下线**（`_pmCPUHalt +0x48`）。旧文档把 `_xcpm_cpu_halt` 当普通封装入口是错误分工。
- `deep_idle_count` 只在 BSP 从 deep-idle MWAIT 返回后 +1，不检查实际进入档位；普通空闲时为 0 是正常口径，**不能用作封装深睡诊断**。
- `_xcpm_idle` 选档条件：表项 flag != 0、ratio/rate 限制、`target_residency <= 距下次 deadline 的剩余空闲时间`。C8 门槛 **1ms**（`0xF4240` ns），C10 2.6ms；旧文档误写为秒（差 1000 倍）。
- 本机 package idle exits 约 920–1707 次/秒，与「深档常因空闲窗口不足未被选择」相符，但未逐次追踪，不能断言唯一原因。
- `model=0xA5` 只把 `_xcpm_config+0xc4` 置 0，关闭 `_xcpm_cpu_halt` 内的 C8–C10 统计读取；**不影响普通 idle 进入，也不影响 PMTelemetry/powermetrics**。
- powermetrics 走 `libIOReport → pmtelemetry → rdmsr`，C8 通道 ID 内嵌 `630`；该路径不读 XCPM C-state 表，**不存在「model 不符导致恒读 0」**。
- Uncore：XCPM 对 MSR 0x620 只有 wrmsr，动态 MBD/Uncore 钳制仅限内部型号 0x200/0x2000（本机 0x1000 不走）；实测 `MSR 0x621 RING_PERF_STATUS` 瞬时 ratio 0x04/0x0c/0x16 → **Uncore 会动态降频，没有锁 4.4GHz**。瞬时值不代表采样期平均。

### 13.4 最终结论

1. **封装 C-state 线收束**：macOS 与 Linux 的真实 C8 驻留都接近零，不存在结构性禁用；整机 4W 差距不应归因于封装 C-state。
2. **核心 C7 patch 保留**（实测放电省 0.85W）。
3. 后续优化优先级：**GPU/显示电源管理** > Uncore 采样期平均 ratio 与功耗关联 > 后台进程分析。
4. 若未来要重启封装方向，需先在同一窗口内同时取原始 0x630 增量与 PKGC_C8_ENTRANCE_COUNTER 增量，区分「真没进」与「计数器问题」。

---

## 13. 最终收束：封装 C-state 非缺陷，Linux 同量级（2026-12-04）

### 13.1 三系统功耗对照（放电、平衡/默认策略、空闲）

| 系统 | 整机放电功耗 | 封装 C-state 口径 |
|---|---|---|
| Linux（Ubuntu 24.04，balanced） | **7.69W** | turbostat `Pkg%pc8` = 81%（**推导值**）|
| macOS 15.8.3（APST 已开） | **11.79W** | powermetrics 直读 MSR 0x630 = 0% |
| Windows（平衡） | **15.74W** | 未测 |

### 13.2 Linux 原始 MSR 实测：真实 C8 驻留仅 1.78%

```bash
sudo rdmsr -0 0x630; sleep 10; sudo rdmsr -0 0x630
# 000000a0eedc0e74 → 000000a10a886500
# 增量 0x1bab84c8 = 464,352,456 周期 ÷ 2.611GHz ≈ 0.178s / 10s = 1.78%
```

- `0x631`（C9）、`0x632`（C10）恒 0 → **RPL-P 最高只到 C8**
- turbostat 的 `Pkg%pc8` 是**多 MSR 组合推导**，不是直接读 0x630；macOS powermetrics 直读 0x630，0% 与 Linux 的 1.78% **同量级**
- 结论：**不存在「macOS 结构性禁用封装 C8」的缺陷**，两系统真实驻留都在低个位数百分比

### 13.3 本轮逆向纠正的错误口径

1. `_xcpm_cpu_halt` 用于**系统睡眠/CPU 下线**，不是普通 idle 的封装入口；普通空闲走 `_xcpm_idle` + 硬件协调
2. `deep_idle_count` 只在 BSP 从 deep-idle mwait 返回后加一，**不检查实际进入哪个 C-state**，普通空闲时为 0 是正常口径
3. `target_residency` 单位是**纳秒**，C8 门槛 1ms、C10 2.6ms（旧文档误写为秒，差 1000 倍）
4. `model=0xA5` 只关闭 `_xcpm_cpu_halt` 里的 C8–C10 统计读取，**不控制普通 idle 进入，也不控制 PMTelemetry**
5. Uncore 实测会动态降频（ring ratio 0x04/0x0c/0x16 变动），**没有锁在 4.4GHz**

### 13.4 4W 差距的真实来源（待查）

Linux 7.69W vs macOS 11.79W 的差距**不来自封装 C-state**，候选方向：
1. **GPU/显示电源管理**（优先）
2. Uncore 采样期平均 ratio 与功耗关联（已排除高频锁定）
3. 后台进程/服务差异

### 13.5 最终状态

- **C-state 内存 patch 保留**：核心 C7 有效，放电省 0.85W
- **封装深睡不再投入**：与 Linux 同量级，非缺陷
- 后续优化转向 GPU/显示电源管理

---

## 14. 突破：Core 0 常驻活跃的根因 = VoodooI2C polling 模式（2026-12-04）

> 第 13 节收束时误以为封装 C-state 与 Linux 同量级即无问题；本轮发现真正问题在核心侧：**一个核从未睡过**。

### 14.1 发现：Core 0 几乎从不睡眠

```text
Core 0 C-state residency: 0.47~0.68%   ← 99.5% 时间活跃
Core 1 C-state residency: 22~62%（部分睡眠）
Core 2/3 C-state residency: 98~99%（正常深睡）
封装 C-state: 全 0%（硬件条件：所有核心深睡才能进封装深档）
```

CPU 整体 92% idle、无高 CPU 用户进程、Load Avg 却高达 10 → 典型的**内核态轮询/短促唤醒**特征。

### 14.2 决定性实验：禁用 VoodooI2C 三件套

禁用 `VoodooI2C` + `VoodooI2CHID` + `VoodooInput`（Enabled=false，重启后）：

| 指标 | 禁用前（polling 运行中） | 禁用后 |
|---|---|---|
| Core 0 驻留 | **0.47~0.68%** | **16~53%** |
| 封装 C-state | 全 0% | **0.63~4.67%（C2/C3）** |

**实锤：VoodooI2C 的轮询模式就是 Core 0 常驻活跃、封装深睡被顶住的根因。** 实验后已恢复三个 kext（config 与备份逐字节一致），触控板功能恢复。

### 14.3 为什么是 polling

本 EFI 的 VoodooI2C 为定制修复版（触控板 D0 上电 + polling 模式，见 README 功能状态表）。轮询模式 = 内核线程持续读取 I2C 控制器状态，该线程常驻 Core 0；中断模式下驱动只在硬件事件时被唤醒。Linux 触控板走原生中断，无此问题——这解释了 Linux 整机 7.69W vs macOS 11.79W 差距的归属。

### 14.4 取舍与后续

- **现状**：polling 换来了触控板可用，代价是 Core 0 不睡 + 封装深睡被顶 + 约 4W 额外功耗
- **解法方向**：查当年改 polling 的原因（断触/卡顿/完全不工作？），若该问题有其他解法，则可改回中断模式，触控板与省电兼得
- **取证教训**：`kextunload` 对有活跃 IOService 实例的 kext 无效（"in use or retained"），验证只能走重启 + config 禁用
- 附带修正：mobiletimerd 曾被怀疑（User% 21~28%），`killall` 重启后 CPU 归 0 但 Core 0 依旧活跃，已排除

---

## 15. 最终修复：触屏 GpioInt pin 修正与中断模式落地（2026-12-04，v2.14.0）

### 15.1 修复链

1. 全局删除 `-vi2c-force-polling` → 触控板正常、触屏失效（中断数据不通）
2. 确认触控板 I2C0 与触屏 I2C1 是**不同控制器** → 可 per-controller 处理
3. Linux 对照：两设备均走 I2C 控制器 APIC 中断（IRQ27/40），GPIO pin 未用
4. Windows 原厂对照：触控板 IRQ 1024、触屏 IRQ 1025（GPIO 逻辑中断）
5. **原厂 DSDT 还原**：TPL1._CRS 在现代 OS 返回 `I2C + SBFI(APIC Interrupt)`，
   `GNUM(0x090E0011)` = `GPCL[14][8] + 0x11` = `0x0140 + 0x11` = **337 = 0x0151**
6. 手写 SSDT-TPL1 的 pin `0xF1`（241）≠ 337 → **pin 抄错，中断注册到错误引脚**
7. 修正 pin 为 `0x0151` 重编译 → **触屏中断模式正常工作**

### 15.2 最终实测数据（放电、静置后）

| 指标 | 改造前（全局 polling） | v2.14.0（中断模式） |
|---|---|---|
| Core 0 驻留 | 0.47~0.68% | **48.68~59.13%（C7 47~58%）** |
| 封装 C-state | 全 0% | **28.62~30.89%（C2/C3/C6）** |
| 封装 C6 | 0% | **4.49~5.47%** |
| Cores Active / 平均活跃核 | ~99% / ≥1 | 43~52% / 0.77~0.89 |
| 触控板 | 正常（polling） | 正常（中断） |
| 触屏 | 正常（polling） | 正常（中断），**灵敏度略降（已知权衡）** |

### 15.3 已知权衡与后续可选项

- 中断模式触屏点击/滑动响应略慢于 polling（中断链路延迟 vs 轮询即时读取）。
  可选项：触屏 I2C 速度 `SPED` 400kHz → 1MHz（`0x00061A80` → `0x00186A00`），未验证。
- 本机 GPCL[14][8]=0x0140、pin=0x11，GNUM=0x0151 由原厂 DSDT 公式严格推导，
  有 Windows/Linux 原厂行为交叉验证，非猜测。

---

## 16. 最终定稿：触屏回退 per-controller polling（2026-12-04，v2.14.1）

### 16.1 中断模式触屏体验不可用

v2.14.0 落地后实机反馈：触屏**严重卡顿**——窗口无法拖动、点击响应慢且偶发变长按、**多点触控失效**。1MHz I2C 提速实验（`SSDT-TPL1-pin0151-1mhz.aml`）无改善，证明瓶颈是中断链路的结构性延迟（GPIO 中断分发 → 内核调度 → I2C 事务排队 → 上报，每份报告全流程），不是总线速度。

### 16.2 为什么 polling 流畅而中断卡（大白话）

- polling：内核线程每秒数千次主动读取，数据一出立刻取走，延迟≈0；代价 = 线程常驻 Core 0
- interrupt：每份触摸报告走「GPIO 中断 → 分发 → 调度 → I2C 事务 → 上报」全流程，触屏高报告率（120Hz+）下延迟累积
- 多点触控失效原因：报告流断续丢失，系统凑不齐完整的多点画面
- Windows/Linux 流畅是因为原生驱动在 I2C 控制器中断里直接处理，无此链路

### 16.3 最终配置（v2.14.1）

- 触控板 I2C0：**中断模式**（GpioInt pin 0xA8 正常，无功耗代价）
- 触屏 I2C1：**per-controller polling**（DeviceProperties `PciRoot(0x0)/Pci(0x15,0x1)` → `force-polling` = DATA `01000000`），流畅但轮询线程常驻
- 全局 `-vi2c-force-polling` 保持删除（触控板不再被拖累）
- SSDT-TPL1 保持 pin 0x0151 修正版（polling 模式下 pin 不参与，但修正值保留以免未来回归）
- efi-tahoe 同步以上改动（未实机验证）

### 16.4 功耗影响（诚实记录）

触屏 polling 使轮询线程常驻 → Core 0 恢复活跃 → 封装深睡再次被顶 → 整机功耗回到约 11.8W 档（v2.14.0 中断模式实测 Core 0 48.7~59.1% 深睡、封装 C6 4.5~5.5% 的收益**仅对不用触屏的用户有效**）。若需省电，可随时删除该 DeviceProperty 切回中断模式（触屏卡顿为代价），或彻底禁用触屏（删 SSDT-TPL1 注入）。

三种模式切换成本均为单条配置改动 + 重启。

### 16.5 实机验证通过（2026-12-04）

v2.14.1 部署重启后确认：触控板中断模式全部功能正常（移动/滚动/缩放/点击/手势）；
触屏恢复到改造前 polling 的流畅度（拖窗口跟手、连续点击无丢失、无误判长按、多点触控恢复）。
本条 4W 功耗调研至此完整闭环：根因（pin 错误）→ 修复（pin 0x151）→ 权衡（中断模式触屏不可用）→ 定稿（per-controller polling）。
