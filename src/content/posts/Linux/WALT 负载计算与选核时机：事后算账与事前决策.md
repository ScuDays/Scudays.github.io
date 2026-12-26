---
title: WALT 负载计算与选核时机：事后算账与事前决策
date: 2026-12-26 14:48:25
modify: 2026-12-26 14:48:25
author: days
category: Linux
published: 2026-12-26
draft: true
---

# WALT 负载计算与选核时机：事后算账与事前决策

在学习 Linux 6.6 + 高通 WALT 调度器时，最容易混淆的两个动作是：**“什么时候计算进程负载”** 与 **“什么时候给进程选核”**。

用一句话概括两者的关系：

> **计算负载是“事后算账”，选核是“事前决策”——先在运行过程中把账算好存进 `task_util(p)`，等下次睡醒要找核时直接查这笔账。**

---

## 1. 一个进程生命周期里的完整闭环

把一个进程 **“上核干活 → 换下睡觉 → 睡醒入队 → 再次上核”** 的循环串起来，就能看清两者的时间边界：

```mermaid
flowchart TD
    A["1. 上核开跑<br/>__schedule() -> pick_eevdf()"] --> B["记下起跑时间 mark_start<br/>walt_update_task_ravg(PICK_NEXT_TASK)"]
    B --> C["2. 跑的过程中 (Tick / 换下睡觉)<br/>walt_update_task_ravg(TASK_UPDATE / PUT_PREV_TASK)"]
    C -- "事后算账: 折算工作量存入 demand_scaled" --> D["3. 睡着了<br/>(带着最新 task_util)"]
    D --> E["4. 睡醒了: try_to_wake_up(p)"]
    E --> F["先推进窗口: walt_update_task_ravg(TASK_WAKE)"]
    F --> G["事前决策: walt_find_energy_efficient_cpu(p)<br/>读取 task_util(p) 选出目标核"]
    G --> H["入队到目标核 rq"] --> A
```

## 2. 进程负载计算（`walt_update_task_ravg()`）：什么时候触发？

高通 WALT 的负载计算入口是 `walt.c` 中的 **`walt_update_task_ravg()`**。它采用**事件驱动**机制——**只要时间往前推进了一段、需要结算工作量，就会触发**。

### 2.1 六大触发入口（Vendor Hooks）

| 触发时机                              | 挂载的 Vendor Hook                                 | `walt.c` 传入的 `event`                                   | 作用                                                   |
| --------------------------------- | ----------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------- |
| **① 上下文切换**（`__schedule()`）       | `android_rvh_schedule`                          | `PUT_PREV_TASK` / `PICK_NEXT_TASK`（未切换传 `TASK_UPDATE`） | 结算刚换下的 `prev` 跑了多少，并给新换上的 `next` 记起跑时间戳 `mark_start` |
| **② 时钟 Tick**（`scheduler_tick()`） | `android_rvh_tick_entry`                        | `TASK_UPDATE`                                          | 防止长任务一直不切换导致负载长期不刷新                                  |
| **③ 任务唤醒**（`try_to_wake_up()`）    | `android_rvh_try_to_wake_up`                    | `TASK_WAKE`                                            | 唤醒选核前，先推进窗口边界、结清过期窗口                                 |
| **④ 跨核迁移**（`set_task_cpu()`）      | `walt_fixup_busy_time` / `walt_migrate_task_rq` | `TASK_MIGRATE` / `TASK_UPDATE`                         | 搬家前在旧核结账，再把负载同步到新核                                   |
| **⑤ 中断记账**                        | `android_rvh_account_irq`                       | `IRQ_UPDATE`                                           | 扣除被硬/软中断抢走的执行时间                                      |
| **⑥ 调频前 / 组更新**                   | `walt_get_indicies` 等                           | `TASK_UPDATE`                                          | 确保读取负载前数据已是最新                                        |

*(注：`walt_update_task_ravg()` 并非只更新当前进程 `p`，它会**一箭三雕**同时更新：任务 `p` 的 `demand` / `pred_demand`、所在 CPU `wrq` 的忙碌时间、以及所属 RTG 线程组的 `grp_time`，并在跨过 16ms 窗口时异步通知 `cpufreq_walt` 调频。)*

---

### 2.2 为什么不能直接用“跑了多少毫秒”？

同样运行 **10 ms**：

* 在 **小核低频** 下干的活很少；
* 在 **超大核满频** 下干的活是好几倍。

为了让大小核、高低频之间的负载可比较，WALT 在 `update_task_rq_cpu_cycles()` 中把**满频超大核定义为 `1024`（满分算力）**，计算出当前时间段的算力折算比例 `wrq->task_exec_scale`：

```text
task_exec_scale = (真实频率 / 最大频率)  ×  arch_scale_cpu_capacity(cpu)
                   └─ 时钟周期有多快 ─┘     └─ 每个时钟周期能干多少活(微架构/IPC) ─┘
```

#### 为什么用硬件周期计数器（`use_cycle_counter`）？

在 `[mark_start, wallclock]` 期间，CPU 频率**未必是固定的**——同簇兄弟核突然拉频、硬件温控（Thermal）或功耗限频（BCL）都可能在中途改掉频率。

* 只看软件记录 `cpu_cur_freq()`，只能拿到结算瞬间的频率；
* 硬件 **Cycle Counter**（`read_cycle_counter()`）像里程表一样记录了真实跳过的时钟周期总数 `cycles_delta`。根据 `1 Hz = 1 cycle/s`，用 `cycles_delta / time_delta` 反推出来的就是**这段时间的真实平均有效频率**。

随后 `update_task_demand()` 再按 `task_exec_scale / 1024` 将实际时间折算成标准工作量，结合 16ms 单窗与最近 5 窗历史得出 **`wts->demand_scaled`**（即选核时用到的 `task_util(p)`）。

---

## 3. 进程选核（`walt_find_energy_efficient_cpu()`）：什么时候触发？

选核只在 **“任务即将找一个核排队”** 时发生，主要分两类场景：

### 3.1 最主要场景：唤醒 / 新建 / 替换程序

当任务从睡眠中醒来（`try_to_wake_up()`），或 `fork` / `exec` 时：

```text
try_to_wake_up(p)
  ├─ 1. walt_update_task_ravg(p, TASK_WAKE)         <-- 先推进窗口
  └─ 2. select_task_rq_fair()
          └─> walt_select_task_rq_fair()
                └─> walt_find_energy_efficient_cpu() <-- 拿着现成的 task_util(p) 选核
```

此时选核函数**不需要重新数周期算工作量**，而是直接读取早就存入 `wts->demand_scaled` 的 `task_util(p)`：

1. 根据 `task_util(p)` 和 boost 确定搜索起止簇；
2. 用 `task_util(p)` 预测放进 `prev_cpu` 后会不会过载（`__cpu_overutilized(prev_cpu, delta)`）；
3. 用 `walt_compute_energy()` 对比哪个核最省电、不卡顿。

### 3.2 补充场景：一直没睡、越跑越重怎么办？

如果一个任务**一直在小核上连续跑、根本没睡**，会不会就再也选不到大核了？

**不会。** 在每个 **Tick** 触发 `walt_update_task_ravg(TASK_UPDATE)` 刷新负载后：

1. `update_misfit_status()` 会发现它已经“小核装不下”（变成 `misfit` 大任务）；
2. 随后高通负载均衡 `walt_lb_tick()` 会主动触发迁移，内部再次调用 **`walt_find_energy_efficient_cpu()`** 为它挑一颗更高算力的空闲核推过去。

---

## 4. 总结对比（含主线 PELT）

| 维度 | 负载计算（算账） | 选核（决策） |
|---|---|---|
| **核心函数（WALT）** | `walt_update_task_ravg()`（`walt.c`） | `walt_find_energy_efficient_cpu()`（`walt_cfs.c`） |
| **核心函数（主线 PELT）** | `update_load_avg()`（`fair.c` / `pelt.c`） | `find_energy_efficient_cpu()`（`fair.c`） |
| **触发时机** | **切换、Tick、唤醒、迁移、中断**（时间往前走就算） | **唤醒、fork/exec、misfit 主动推送**（要找核排队才选） |
| **读写关系** | **写** `task_util(p)`、`cpu_util(cpu)`、`grp_time` | **读** `task_util(p)`、`cpu_util(cpu)` 做选核与能耗对比 |
