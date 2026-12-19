---
title: Linux 6.6 总体调度（GKI + 高通 WALT）
date: 2026-12-19 11:23:00
modify: 2026-12-19 11:23:00
author: days
category: Linux
published: 2026-12-19
draft: true
---

# Linux 6.6 总体调度（GKI + 高通 WALT）

在 Linux 6.6 + 高通 QCS7790 平台上，调度系统由 **GKI 主线调度框架（EEVDF + EAS）** 与 **高通 WALT 调度模块（通过 Vendor Hooks 接管）** 两层协同组成。

---

## 1. 宏观调度架构与核心变化

### 1.1 调度类优先级（从高到低）
- **Stop**（内核迁移/热插拔专用） > **DL（Deadline）** > **RT（实时）** > **CFS / Fair（普通进程，绝大多数应用）** > **Idle（空闲线程）**
- 每个 CPU 的运行队列 `struct rq` 维护了硬件最大算力 `cpu_capacity_orig` 与当前可用算力 `cpu_capacity`（扣除 DL/RT/IRQ 以及 **温控降频压力 `thermal_pressure`**）。
- 6.6 全面引入 **`uclamp`（`uclamp_min` / `uclamp_max`）**，可在任务粒度直接干预选核起点与最低/最高算力需求。

### 1.2 单核选任务算法：EEVDF 替代旧版 CFS

虽然调度类仍叫 `fair_sched_class`，但 Linux 6.6 主线在 `fair.c` 中已用 **EEVDF（Earliest Eligible Virtual Deadline First）** 替代了旧版纯 `vruntime` 挑选逻辑：

- **红黑树与资格判断**：维护队列平均虚拟时间 `avg_vruntime()` 和任务虚拟滞后量 `se->vlag`，通过 `entity_eligible()` 判断任务是否有资格运行。
- **核心改动位置**：
  - `pick_next_entity()` → 调用 `pick_eevdf()`，挑选“有资格且 `deadline` 最早”的任务；
  - `check_preempt_wakeup()` → 基于 `vlag` 和 `deadline` 决定唤醒抢占；
  - 配套在入队/出队维护 `avg_vruntime` 与 `vlag`，在 `update_curr()` 中推进 `deadline`。

---

## 2. GKI Vendor Hooks 与高通 WALT 接管机制

在 GKI 架构下，主线 `fair.c` 保留原生代码，但在关键决策点插入了 **Android Vendor Hooks**，高通 WALT 模块借此接管选核与负载均衡。

### 2.1 唤醒选核入口
1. 唤醒入口：`try_to_wake_up()` → `select_task_rq()` → `select_task_rq_fair()`（`kernel/sched/fair.c`）。
2. 在函数入口处触发 `trace_android_rvh_select_task_rq_fair()`，回调高通的 **`walt_select_task_rq_fair()`**，直接调用 **`walt_find_energy_efficient_cpu()`**（`kernel/sched/walt/walt_cfs.c`）。
3. 只要返回的 `target_cpu >= 0`，主线 `select_task_rq_fair()` 直接返回，**完全绕过主线后续的原生 EAS（`find_energy_efficient_cpu`）与传统均衡代码**。

### 2.2 `walt_find_energy_efficient_cpu()` 选核漏斗流程

```mermaid
flowchart TD
    A["walt_select_task_rq_fair() -> walt_find_energy_efficient_cpu()"] --> B["1. 入口安全/防风暴: many_wakeup / !cpu_array"]
    B --> C["2. 业务快路径: PIPELINE / YIELD / SYNC_WAKEUP"]
    C -- 未命中 --> D["3. walt_find_best_target() 筛选候选核"]
    D --> D1["CLUSTER_PACKING_FASTPATH (簇内打包)"]
    D1 -- 命中 --> Z["返回 target_cpu"]
    D1 -- 未命中 --> D2["PREV_CPU_FASTPATH (留守原核)"]
    D2 -- 命中 --> Z
    D2 -- 未命中 --> D3["遍历各簇挑候选核 (浅睡 idle 0 优先)"]
    D3 --> E["4. 快捷放行: weight==1 / need_idle / !energy_eval_needed"]
    E -- 需算账 --> F["5. prev_cpu 基准能耗 + 候选核能耗比拼 walt_compute_energy()"]
    F --> G["6. 防抖动回退保护 (<= 3.125% 放弃迁移) & 合法性兜底"]
    G --> Z
```

关键特性：

- **快路径优先**：`PIPELINE_FASTPATH`、`YIELD_FASTPATH`、`SYNC_WAKEUP`、`CLUSTER_PACKING_FASTPATH`、`PREV_CPU_FASTPATH` 命中后均**直接跳过能耗计算**。
- **浅睡优先**：遍历各簇挑选空闲核时，通过 `walt_get_idle_exit_latency()` 优先选择退出延迟最小的浅睡核（`idle 0`），避免吵醒深睡核。
- **防抖动保护**：比拼完能耗后，若省电收益不超过 `prev_energy >> 5`（约 3.125%）且非高算力往低算力下迁，则保留在 `prev_cpu`。

---

## 3. WALT 负载追踪、过载判断与变频时序

### 3.1 任务负载计算与窗口大小
- **时间折算**：在 `scale_exec_time()`（`walt.c`）中，将任务实际运行时间 `delta` 乘以当前核的频率与核型算力系数 `task_exec_scale / 1024`，归一化为等效工作量。
- **窗口跨度**：单个 WALT 窗口 `DEFAULT_SCHED_RAVG_WINDOW` 默认为 **16 ms**（`CONFIG_HZ_300` 下为 ~16.67 ms，`walt.h`），结合最近 `RAVG_HIST_SIZE`（5 个窗口，约 **80 ms**），采用 `WINDOW_STATS_MAX_RECENT_AVG` 策略（取最近 1 个窗口与 5 窗口均值的较大者）得出 `task_util(p)`（`demand_scaled`，范围 `0 ~ 1024`）。
- **先算负载，再变频**：每次任务切换、Tick、入队/出队时，先按刚跑完那段时间的频率结算 `walt_update_task_ravg`，再由 `cpufreq_walt` 根据新负载决定目标频率。

### 3.2 过载判断：`__cpu_overutilized()`

在 `walt.h` 中定义：

```c
(capacity_orig_of(cpu) * 1024) < ((cpu_util(cpu) + delta) * sched_capacity_margin_up[cpu])
```
- `cpu_util(cpu)` 为该核上当前所有可运行任务的 `demand_scaled` 累加值（`cumulative_runnable_avg_scaled`）；若任务刚唤醒（`TASK_WAKING`），则加上 `delta = task_util(p)` 一起预测是否过载。

---

## 4. CFS 负载均衡链路（6.6 + WALT）

1. **周期性均衡**：Tick 触发软中断 → `rebalance_domains()` → `load_balance()`。
2. **空闲核拉取**：主线 5.0 的 `idle_balance()` 在 6.6 已更名为 **`newidle_balance()`**（`fair.c`）。
3. **高通 WALT 跨簇均衡控制（`walt_lb.c`）**：
   - **高算力核向低算力核拉活**（`walt_lb_find_busiest_from_lower_cap_cpu()`）：要求源核必须有排队（`h_nr_running >= 2`）或存在大任务（`nr_big_tasks`），且源核已 `cpu_overutilized()`，避免空闲大核/超大核无故拉走任务。
   - **低算力核向高算力核拉活**（`walt_lb_find_busiest_from_higher_cap_cpu()`）：明确要求源核 `h_nr_running >= 2` 且过载，因此独享超大核的单个任务不会被大核拉回。
   - **主动推送（Misfit / Active Balance）**：在 `walt_lb_tick()` 中检测到 `misfit_task_load` 时，直接调用 `walt_find_energy_efficient_cpu()` 挑选更高算力的空闲核推过去。

---

## 5. EAS 底座：Energy Model（能耗模型）

- **主线 6.6 接口**：`compute_energy()` 调用 `em_cpu_energy(pd->em_pd, max_util, busy_time, eenv->cpu_cap)`（`fair.c`），支持传入考虑限频/温控后的 `cpu_cap`。
- **高通 WALT 接口**：`walt_compute_energy()` → `walt_pd_compute_energy()` → `walt_em_cpu_energy()`（`walt_cfs.c`），最终以 **`cost * sum_util`** 估算性能域能耗。
- **共同局限**：两者在能量公式中均明确**忽略 idle 态开销**（同簇 `idle 0` 空闲核的静态漏电不计入 `sum_util`），主要靠前段的 `CLUSTER_PACKING_FASTPATH` 和 `idle 0` 浅睡优先来间接降低整簇唤醒功耗。

---

## 6. 空闲兜底与核隔离：CPUIdle + `core_ctl`

1. **CPUIdle（C-states）**：与典型高通平台一致，`idle 0`（C1 关时钟/不断电）、`idle 1`（C3 核心断电+刷缓存）、`idle 2`（C4 整簇所有核空闲后关 PLL/簇电源域）。
2. **`core_ctl` + `walt_halt`（轻量级暂停）**：在 `core_ctl.c` 中通过 `min_cpus`、`busy_up_thres` 等策略对空闲核执行轻量级暂停（`cpu_halted`）。被暂停的核心直接退出唤醒选核与负载均衡，需要时毫秒级恢复，避免了传统 CPU 热插拔的高昂延迟。
