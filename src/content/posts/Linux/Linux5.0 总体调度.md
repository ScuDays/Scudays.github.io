---
title: 5.0总体调度
date: 2026-12-17 22:57:45
modify: 2026-12-17 22:57:45
author: days
category: Linux
published: 2026-12-17
draft: true
---
# 5.0 总体调度

**总体脉络图**

### 1. 宏观调度架构（按优先级从高到低）
- **DL（Deadline）** > **RT（实时）** > **CFS（普通进程，绝大多数应用）** > **Idle（空闲线程）**
- 每个 CPU 都有自己的运行队列 `struct rq`（里面记录了硬件最大算力 `cpu_capacity_orig` 和扣除高优先级/中断后的可用算力 `cpu_capacity`）。

---

### 2. CFS 的四大负载均衡链路
1. **唤醒 / 创建选核（`select_task_rq_fair`）**：
   - `fork` / `exec`：走 `find_idlest_cpu()`（找最闲的核）。
   - `wakeup`（唤醒）：
     - **开启 EAS 且未过载**：走 **`find_energy_efficient_cpu()`**（能耗优先）。
     - **未开启或已过载（`overutilized`）**：走 `select_idle_sibling()`（性能/缓存亲和优先）。
2. **周期性均衡（Tick 触发软中断）**：`trigger_load_balance()` → `load_balance()`。
3. **空闲均衡（CPU 即将 idle 前）**：`idle_balance()` → `load_balance()`（以及 `nohz_idle_balance`）。
4. **主动均衡（拉不动正在跑的任务时）**：`active_load_balance_cpu_stop()` 强行把任务推走。
   *(注：在 EAS 生效且未过载时，2 和 3 会主动抑制，避免破坏省电布局。)*

---

### 3. EAS 的核心底座：Energy Model（能耗模型）
- **注册阶段**：CPUFreq / 固件驱动在初始化时调用 `em_register_perf_domain()` → `em_create_pd()`，为每个性能域（簇）建一张 `em_perf_domain` 表，里面按频率从低到高存着每个 OPP（`em_cap_state`：`frequency`、`power`、以及框架算好的相对代价 `cost`）。
- **选核阶段**：EAS 现场遍历各簇，调用 `em_pd_energy(pd, max_util, sum_util)`：
  - 用簇内最忙核的 `max_util` 决定整个簇要跑的频率与 `cs->cost`；
  - 用 `cs->cost * sum_util / scale_cpu` 算出整个簇的动态功耗，挑总能耗最低的核。

---

### 4. 空闲兜底：CPUIdle（C-states）
- 当核彻底没任务跑时，由 CPUIdle Governor 决定睡多深（对应 Perfetto 里的 `idle 0 / 1 / 2`）：
  - `idle 0`（C1）：只关核心时钟（WFI），不断电，唤醒最快（EAS 忽略其漏电）。
  - `idle 1`（C3）：核心断电 + 刷缓存，省电但唤醒慢。
  - `idle 2`（C4）：整簇所有核都空闲时，关 PLL 和簇电源域。