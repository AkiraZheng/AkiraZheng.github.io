---
title: 虚拟化：Cube ARM 增量快照标脏：先分清写入路径，再讨论标脏机制
date: 2026-12-27 03:50:00
tags:
categories:
    - [虚拟化]
    - [内存]
---


> 核心问题：**guest RAM 被谁写、哪一层能观察到这次写入、观察结果如何进入快照。**
>
> **核心结论（TL;DR）：**
>
> 1. **KVM dirty log 不是 guest RAM 的完整脏集**；它只直接覆盖 vCPU 经 Stage-2 写入的页面。
>
> 2. **VMM 设备模拟代码写 guest RAM**，必须依赖 VMM 自己的 `AtomicBitmap` 补标。
>
> 3. **HDBSS 优化的是 vCPU 的 Stage-2 标脏路径**，不会替代 VMM 的 `AtomicBitmap`。
>
> 4. **外部 DMA 写入**目前 S1 / S2 标脏均未自然覆盖，是独立的正确性边界。

---

## 0. 先弄清 Cube 的模板、快照与沙箱

Cube 的沙箱不会直接从镜像启动，而是从模板或快照创建。这决定了 guest RAM 的初始映射形态，也决定了第一次 Commit 能用哪种 snapshot type：

| 创建方式 | 来源是否带内存 | guest RAM 的初始映射 | 第一次 Commit |
| :--- | :--- | :--- | :--- |
| 从普通模板启动 | 不带。模板由 OCI 镜像转换而来，只含镜像和配置 | `MAP_ANONYMOUS`，所有页都是匿名页，即冷启动 | 只能 `full` |
| 从 app snapshot 模板启动 | 带。对运行中的沙箱做 AppSnapshot 得到的模板，含内存快照，用于快速启动 | 以模板内存为底的 `MAP_PRIVATE` 文件映射 | `soft-dirty`，以模板内存为底 |
| 从用户快照创建 / Resume | 带 | 以快照内存为底的 `MAP_PRIVATE` 文件映射 | `soft-dirty`，以来源为底 |

后文凡是说“冷启动”，都指第一种；凡是说“restore”，指后两种。三种 snapshot type（`full`、`incremental`、`soft-dirty`）的含义见 2.3 节。

---

## 1. 全局总览：四种机制与核心公式

先建立全局视图，把四种标脏相关机制放在同一张表里：

| 机制 | 观察层次 / 对象 | 记录位置 | 是否需要 VMM `AtomicBitmap` | 语义 / 用途 |
| :--- | :--- | :--- | :--- | :--- |
| **Host S1 匿名页扫描标脏（`pagemap_anon`）** | VMM PTE 的 CoW / file-to-anon 状态 | `/proc/self/pagemap` | 否 | 自 restore 以来被写过的全部页（无法逐轮清零） |
| **Host S1 soft-dirty 标脏** | VMM PTE bit 55 | `/proc/self/pagemap`（由 `clear_refs(4)` 重新武装） | 否 | 自上次 `clear_refs(4)` 以来被写过的页（仅 x86） |
| **KVM S2 标脏（dirty log）** | vCPU 对 guest RAM 的 Stage-2 写入 | KVM memslot dirty bitmap | **需要**（补齐 VMM 写） | 通过是否 CLEAR，既能写自 restore 以来的全部脏页，也能写自上次 CLEAR 以来的脏页 |
| **KVM S2 标脏 + HDBSS** | 硬件辅助记录 vCPU Stage-2 dirty-state 变化 | HDBSS buffer → KVM dirty bitmap | **仍需要**（补齐 VMM 写） | 优化 S2 的 vCPU 写标记成本 |

**完整脏集公式（不含外部 DMA）：**

```text
Host S1 标脏:
  dirty_vmm_and_guest ≈ host PTE CoW / soft-dirty 标脏观察结果

KVM S2 标脏:
  dirty_all = KVM_vCPU_dirty ∪ VMM_AtomicBitmap
```

*(注：本文描述的 Cube 实现基于 [KunpengSDK/CubeSandbox PR #13](https://gitcode.com/KunpengSDK/CubeSandbox/pull/13) 及 [KunpengSDK/kernel PR #1](https://gitcode.com/KunpengSDK/kernel/pull/1)，完整证据边界见第 6 节。)*

---

## 2. 第一性原理：先分清三个维度

### 2.1 维度一：谁写了 guest RAM？

对没有外部设备直通的普通 virtio VM，至少有两类写入者：

- **vCPU**：guest 指令直接写 guest RAM。
- **VMM**：设备模拟代码代表 guest 写 guest RAM（如 virtio-net 收包、virtio-vsock 收包、virtio-blk 读盘）。

若存在 VFIO、vDPA 等外部设备，还有第三类：**外部设备 DMA 写**。

### 2.2 维度二：哪个观察点能看到写入？如何发现脏页？（S1 标脏与 S2 标脏的区别）

这里的 **S1 标脏 / S2 标脏** 指的是观察的页表层次，而不是 guest 自己的 Stage-1 页表：

- **Host S1 标脏**：VMM 进程页表，观察 `HVA → host page` 的映射变化。
- **KVM S2 标脏**：KVM Stage-2 页表，观察 `IPA → host page` 的 guest 访问。

同一块 guest RAM（同一 HPA）通常同时映射到这两个视角：

```mermaid
flowchart LR
    subgraph Guest["Guest 地址空间"]
        GVA["guest VA"] -->|"guest Stage-1（guest 页表）"| IPA["IPA"]
    end
    subgraph VMM["VMM 进程地址空间"]
        HVA["HVA"]
    end
    IPA -->|"KVM Stage-2（KVM 维护的页表）"| HPA["HPA<br/>host 物理页"]
    HVA -->|"host Stage-1（VMM 进程页表）"| HPA
    DMA["设备 DMA"] -->|"IOMMU / SMMU"| HPA
```

由此得出不同写入路径的 kvm 可见性：

| 写入来源 | 写入路径 | KVM Stage-2 dirty log 能否直接观察 |
| :--- | :--- | :--- |
| **vCPU 写** | guest VA → guest Stage-1 → IPA → KVM Stage-2 → host page | 能 |
| **VMM 写** | VMM HVA → host Stage-1 → host page | 不能，需 VMM 补标 |
| **外部设备 DMA** | 设备 DMA → IOMMU/SMMU → host page | 不能由上述两张位图自然覆盖 |

### 2.3 维度三：三种 snapshot type 各自写出哪些页，收割后是否 CLEAR

Cubelet 对外保留 `incremental`、`soft-dirty`、`full` 三个 `SnapshotType`，这是 Cubelet 与 hypervisor 之间的接口；从 S1 标脏演进到 S2 标脏时，接口名称不变，变的是底层实现。

Cube 用过的标脏方式有三种：

- **匿名页扫描标脏**：restore 后 guest RAM 是以快照文件为底的 `MAP_PRIVATE` 映射，被写过的页会 CoW 成匿名页。扫描 `/proc/self/pagemap`，把所有匿名页都当作脏页保存。它只能表达“自 restore 以来写过”，没有逐轮清零的手段。
- **soft-dirty 标脏**：在匿名页的基础上，向 `/proc/self/clear_refs` 写 `4` 划出一个窗口；上一轮 `clear_refs` 之后被写过的页会在 pagemap 的 bit55 置位，把这些页（与匿名页取交集）当作脏页。它依赖 `CONFIG_MEM_SOFT_DIRTY`，x86 有，ARM64 没有。
- **S2 标脏（KVM dirty log + VMM `AtomicBitmap`）**：vCPU 的写由 KVM 记在 stage-2 dirty bitmap，VMM 设备模拟的写由 `AtomicBitmap` 记录，收割时取两张位图的并集。位图可以清零，所以既能表达“自 restore 以来写过”，也能表达“自上次 CLEAR 以来写过”。HDBSS 是 S2 的硬件加速。

写出脏页之后还有一件事要决定，是否 **CLEAR**。CLEAR 指把记录脏页的位清掉，并让这次清零对后续访问生效，目的是让下一轮从一个空窗口开始记录，得到自上次 CLEAR 以来的增量；对 soft-dirty 标脏还有一层含义，重新写保护之后，写操作才会再次触发缺页并把位置上。三种机制对 CLEAR 的支持能力不同：

- soft-dirty 在 x86 上每轮必清，而且是整进程，ARM64 不支持；
- 匿名页扫描标脏无法清；
- S2 两者都能做，由 snapshot type 决定。

- **S2 标脏** 下的 CLEAR 是 `KVM_CLEAR_DIRTY_LOG`：清掉位图中指定的脏位，对这些页重新写保护，并做 stage-2 TLBI
  - **是否一定执行 CLEAR：否**，不同 type 的 snapshot 根据需要决定是否触发 CLEAR。这里的 CLEAR 只针对 KVM 位图；VMM 的 `AtomicBitmap` 每次收割都会 `get_and_reset()`，与类型无关。
- **S1 的 soft-dirty 标脏** 下的 CLEAR 是 `clear_refs(4)`：清掉全部 PTE 的 soft-dirty 位并重新写保护，再经 MMU notifier 让 KVM 清掉全部 stage-2 页表项并刷 TLB。范围是整进程，内核接口没有范围参数。
  - **是否一定执行 CLEAR：是**。两个例外：
    - `clear_refs(4)` 失败时记录警告并解除武装，下一轮退回匿名页扫描标脏；
    - ARM64 内核不支持，根本不执行。
- **匿名页扫描标脏**：restore 后 guest RAM 全部映射成**文件页且只读**，写时靠 **CoW 重新映射成匿名页**，所以匿名页集合就是自 restore 以来被写过的全部页。它依靠 CoW 在运行时自动留下标记，不需要额外的重新武装步骤，也没有清零手段，因此只能得到自 restore 以来的累计集合。它不是“不需要”CLEAR，而是“不执行 CLEAR，也无法 CLEAR”。如果要用它做逐轮增量，缺的是整个机制，而不是一次调用。
  - **是否一定执行 CLEAR：一定不执行 CLEAR。**

每种 snapshot type 要写出哪些页，由 Cubelet 给它准备的目标文件决定；收割后是否 CLEAR 则跟随类型：`soft-dirty` 要给下一轮开新窗口，所以清；`incremental` 不开新窗口，所以不清。

| snapshot type | 目标文件 | 需要写出哪些页 | 未使能 S2 标脏（纯 S1 标脏方式） | 使能 S2 标脏后的方式 | 收割后是否需要 CLEAR | 谁会用它 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `full` | 新建的空文件 | **guest RAM 的全部页** | 不用标脏，直接写全部页 | 不用标脏，直接写全部页 | 不涉及 | 从普通模板冷启动（不带内存快照）后的第一次快照；找不到任何可用镜像时的回退 |
| `incremental` | 上次 restore 那份镜像的克隆 | 自上次 restore 以来**被写过的全部页** | 匿名页扫描标脏：所有匿名页都当作脏页写出 | KVM 位图 ∪ `AtomicBitmap` | 不需要 | Pause；<br>Commit （在上一份快照丢失时） |
| `soft-dirty` | 上一份快照的克隆 | 自上一次 **CLEAR 以来被写过的页** | **x86 soft-dirty 标脏**：匿名页 ∩ bit55，即上轮 `clear_refs(4)` 后写过的页。<br>**ARM64**：退化为匿名页扫描标脏，每轮写全部匿名页 | KVM 位图 ∪ `AtomicBitmap` | 只有匿名页扫描时不需要，另外两种都需要 | Commit 的正常路径 |

`full` 不查询标脏结果：没有镜像可以做比较，所以直接写出全部页。另外两种要求目标文件已经是对应镜像的克隆，只在这些页的位置上原地覆写。

```mermaid
flowchart TB
    W["写入来源"] --> V["vCPU 写"]
    W --> M["VMM 设备模拟写"]
    W --> D["外部 DMA 写"]

    V --> T["标脏手段（由配置与架构决定）"]
    M --> T
    T --> G1["S1 匿名页扫描标脏<br/>读 pagemap 的 PM_FILE 位"]
    T --> G2["S1 soft-dirty 标脏<br/>读 pagemap bit55 + clear_refs(4)"]
    T --> G3["S2 标脏：KVM dirty log (vCPU 写) + VMM AtomicBitmap (VMM 写)<br/>HDBSS 是 S2 标脏的硬件加速"]

    D --> X["当前 S1 / S2 标脏都未覆盖"]
    G1 --> U["得到可收割的脏集"]
    G2 --> U
    G3 --> U
    U --> S["按 snapshot type 输出"]
    S --> I["incremental：写自 restore 以来的全部脏页<br/>不需要 CLEAR"]
    S --> C["soft-dirty：写自上次 CLEAR 以来的脏页<br/>写文件成功后需要 CLEAR（匿名页扫描标脏时不需要）"]
    S --> F["full：写全部 guest RAM<br/>不查询标脏结果<br/>不需要 CLEAR"]
```

这张图是后文的主线：**先覆盖写入来源，再选择观察点，最后按 snapshot type 决定写出哪些页、收割后是否 CLEAR。**

---

## 3. 业务操作层：Cube 快照操作的演进

三种 `SnapshotType` 的含义见 2.3 节。本节看 Cubelet 的各个操作分别选用哪一种，以及支持 S2 标脏前后的底层实现的变化。

本节反复用到三个与“底镜像”有关的概念，先用一条时间线说明前两个：

```text
从普通模板冷启动：没有 restore 镜像，上一份快照一开始为空
      Create VM X├─ Commit #1 ──► full：没有底镜像，新建空文件写入全部内存，生成 Z1（此后上一份快照 = Z1）
                 ├─ Commit #2 ──► soft-dirty：以 Z1 为底（内容仍接近全量）
                 │      └─ Commit #3 起 ──► soft-dirty：真正的逐轮增量
                 └─ Pause ──► full：没有 restore 镜像，新建空文件写入全部内存，生成 P；VM 销毁
                        └─ Resume ──► 新 VM 以 P 为 restore 镜像，上一份快照 = P
                               ├─ Commit #1 ──► soft-dirty：以 P 为底（真正的增量）
                               └─ Pause ──► incremental：以 P 为底写自 restore 以来的全部脏页，生成 P2；VM 销毁

restore 镜像 = S0（VM 这一次启动时从哪份镜像恢复的，Commit 不会改变它；
                 来源是 Create 时的用户快照 / app snapshot 模板，或 Resume、Rollback 所用的快照）
                 │
      Create VM Y├─ guest 写了页 A ──► Commit #1 ──► soft-dirty，以 S0 为底，生成 S1（上一份快照 = S1）
                 ├─ guest 写了页 B ──► Commit #2 ──► soft-dirty，以 S1 为底，生成 S2（上一份快照 = S2）
                 └─ ...
                 └─ Pause ──► incremental，以 S0 为底写自 restore 以来的全部脏页，生成 P；VM 销毁
                       └─ Resume ──► 新 VM 以 P 为 restore 镜像，上一份快照 = P
             任一运行中的 VM（包括冷启动后已有快照的 VM）── Rollback 到快照 R ──► 不写快照，当前状态丢弃；
                   新 VM 以 R 为 restore 镜像，上一份快照 = R
                             └─ Commit #1 ──► soft-dirty，以 R 为底（真正的增量）
```

- **restore 镜像（也就是上述的 为底 ）**：沙箱**上一次 restore 时所用的镜像**，即图中的 S0。
- **上一份快照**：沙箱**当前绑定的快照**，即图中随 Commit 前进的 S1、S2。Commit 优先以它为底发 `soft-dirty`；Rollback 后指向回滚目标。

- **自己的内存卷（磁盘，非内存）**，即 restore 镜像在某种部署方式下的落点。它是 Create 时为沙箱单独铸造的一块**磁盘卷**，里面存放的是 guest RAM 的镜像文件，不是运行时的内存；运行中的 VM 以它为底做 `MAP_PRIVATE` 映射。内存卷只在下列情况下存在：

| Create 的方式 | 是否有自己的内存卷 | 原因 |
| :--- | :--- | :--- |
| 跨节点 Resume（导入 pause 包） | 有 | pause 包的内存被导入到这块沙箱私有的盘上，本地没有 pause catalog 可用 |
| 同节点 S3 后端的 pause-resume 克隆 | 有 | 从 pause 快照克隆出沙箱私有盘 |
| XFS 后端从 app snapshot 模板启动 | 无 | 直接以模板 catalog 里的内存对象做 `MAP_PRIVATE` 映射，不为沙箱另铸私有盘 |
| XFS 后端的 Resume | 无 | 同节点保留 pause catalog，直接以 pause 快照的内存卷对象做 `MAP_PRIVATE` 映射 |

Cubelet 写快照时按下面的顺序逐档尝试，决定发哪种 snapshot type（每行从左往右读，前一档不满足才看下一档）：

**⬆ 图 3-1：Cubelet 为 Commit / Pause 选用 snapshot type 的顺序**

```mermaid
flowchart TB
    subgraph CM["Commit：按顺序尝试"]
        direction LR
        C1["上一份快照还在？"] -- 是 --> T1["soft-dirty<br/>基于上一份快照"]
        C1 -- 否 --> C2["restore 镜像或自己的内存卷还在？"] -- 是 --> T2["incremental<br/>基于 restore 镜像"]
        C2 -- 否 --> T3["full<br/>基于空镜像文件"]
    end
    subgraph PA["Pause：按顺序尝试"]
        direction LR
        P1["restore 镜像还在？<br/>（自己的内存卷 / 启动祖先 / catalog 基准）"] -- 是 --> T2b["incremental<br/>基于 restore 镜像"]
        P1 -- 否 --> T3b["full<br/>基于空镜像文件"]
    end
    CM ~~~ PA
```

- Create、Resume、Rollback、Destroy、热迁移不写快照，不涉及 snapshot-type 类型选择。
- **Pause 从不选 `soft-dirty`**：它固定以 restore 镜像为底，所以只会落在 `incremental` 或 `full`。
- **类型的选择与标脏后端无关**。Cubelet 不关心 S2 标脏是否启用，只看有没有可用的镜像；同一个 `soft-dirty` 类型，S2 标脏下写出真正的逐轮增量，x86 的 S1 标脏下第二轮起才是真增量，ARM64 的 S1 标脏下每轮都退化为全部匿名页。这就是“接口名称不变，底层实现变”的具体含义。

对应代码：Commit 走 `prepareCommitMemoryArtifact()`，Pause 走 `preparePauseMemoryArtifact()`。

### 3.1 支持 S2 标脏之前的行为（x86 基线）

| 操作 | 选用的 snapshot type | 前置状态 | 产物 | VM 去向 | 脏页窗口 | 标脏手段 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Create（从普通模板启动）** | 不发快照 | 无 | 无 | 新 VM 冷启动 | 无基础镜像 | 无。普通模板由镜像制作、不带内存快照，guest RAM 为 `MAP_ANONYMOUS`，**第一次 Commit 必须为 `full`**，拷贝 vmm 全部内存到镜像中，不需要标脏。带内存快照的 app snapshot 模板见下一行 |
| **Create（从快照或 app snapshot 模板）** | 不发快照 | 无 | 无 | 新 VM 从快照恢复 | 自本次恢复起 | 以来源快照或 app snapshot 模板的内存为底的 `MAP_PRIVATE` 文件页映射。这份来源就是“上一份快照”，**第一次 Commit 以它为底发 `soft-dirty`** |
| **Commit** | 三种都可能，按顺序逐档尝试，见 ⬆ 图 3-1 | `RUNNING` | 用户快照 `snap-*` | **继续运行** | 自上一次 Commit 重新武装起 | **`soft-dirty`**：写 `anon ∩ bit55`，再写 `clear_refs(4)` 开启下一轮；上份快照丢失时降级为匿名页累计 |
| **Pause** | `incremental` 或 `full`，见 ⬆ 图 3-1 | `RUNNING` → `PAUSING` | pause 快照 | **销毁** | 自 restore 以来被写过的全部页 | **匿名页扫描标脏**：写全部 `PM_FILE=0` 的页，不清位 |
| **Resume** | 不发快照 | `PAUSED` | 无 | 新 VM 从 pause 快照恢复 | 自本次恢复起 | 映射为 `MAP_PRIVATE`文件页，集合与窗口从空开始 |
| **Rollback** | 不发快照 | `RUNNING` | 无 | 从目标 `snap-*` 重建 VM | 自本次恢复起 | 同 Resume。不写快照：Rollback 的目的就是丢弃当前 VM 状态、回到目标快照，无需保存 |
| **热迁移** | 不发快照 | `RUNNING` | 无 | 继续运行 | 迁移迭代窗口 | legacy KVM dirty-log，每轮 `KVM_GET_DIRTY_LOG` 清位；与快照的 S1 标脏手段无关 |
| **Destroy** | 不发快照 | 任意 | 无 | 销毁 | 结束 | 无 |

**ARM64 在 S1 标脏时代的痛点：**
ARM64 内核没有启用 `CONFIG_MEM_SOFT_DIRTY`，因此上表中所有 `soft-dirty` 都会退化为**匿名页扫描标脏**的累计语义。导致连续 Commit 时**每轮都要重写自恢复以来的全部匿名页**，进而导致**快照体积线性增长、磁盘消耗大、打快照耗时长**。不过由于不调用 `clear_refs(4)`，也避免了整进程写保护和 KVM 拆映射的代价。

### 3.2 支持 S2 标脏之后的变化

- 表中基于 pagemap 的匿名页扫描标脏和 soft-dirty 标脏全部由 **KVM S2 标脏（dirty-log + `AtomicBitmap`）** 取代。
- **`incremental`（Pause，以及上一份快照丢失时的 Commit）**：不开新窗口，只 GET 不 CLEAR；对 Pause 来说 VM 随即销毁，更没有清脏与刷 TLB 的必要。
- **`soft-dirty`（如 Commit）**：快照文件写入成功后执行 CLEAR，snapshot 完成后 vmm会继续运行，开启下一轮增量标脏。
- **两点例外**：
  - `full` 这个 snapshot type 用于从普通模板冷启动后的第一次快照，或找不到任何可用镜像时的回退，所以依然必须全量写出，跟标脏无关。
  
  - 热迁移仍使用 KVM dirty-log，因与 S2 标脏共用同一份位图，**两者互斥**。
- **HDBSS**：是 S2 标脏之上的硬件加速，对外接口和语义不变。

---

## 4. 机制深潜：从 Host S1 到 KVM S2 与 HDBSS

### 4.1 Host S1 标脏：通过 VMM 进程页表反推脏页

Host S1 标脏有两种基于 `/proc/self/pagemap` 的观察方式：

| 项目 | 匿名页扫描标脏（`pagemap_anon`） | soft-dirty 标脏 |
| :--- | :--- | :--- |
| **观察依据** | `PM_FILE` 位（file-backed → anonymous 的 CoW 结果） | PTE bit 55 |
| **判定条件** | `swapped \|\| (present && !PM_FILE)` | `anon ∩ bit55` |
| **能否逐轮清零** | 不能 | 能，向 `/proc/self/clear_refs` 写入 `4` |
| **扫描复杂度** | O(总内存)，每页读 8 字节 | O(总内存)，每页读 8 字节 |
| **对页表的影响** | 只读状态，不重新写保护、不 unmap（优势） | 清位时重新写保护全部 PTE、触发 KVM unmap 与 TLB 刷新（劣势） |

#### `pagemap_anon 标脏` 的形成路径与局限

快照恢复时，VMM 以快照文件为底建立 `MAP_PRIVATE` 映射。无论是 vCPU 写还是 VMM 写，第一次写入都会触发 CoW，将文件页变为匿名页：

```mermaid
sequenceDiagram
    participant G as guest vCPU
    participant K as KVM Stage-2 fault
    participant H as host MM / VMM PTE
    G->>K: 写 IPA，触发 Stage-2 fault
    K->>H: 按 HVA 以写意图取页（GUP，带 FOLL_WRITE）
    H->>H: CoW：分配匿名页，复制文件页内容
    H->>H: PTE 改为指向匿名页并置可写（file-backed → anonymous）
    H-->>K: 返回该匿名页的 pfn
    K->>K: 建立可写 Stage-2 映射
    K-->>G: 返回 guest，重试写入
    Note over H: 此刻 pagemap 中该页 PM_FILE=0，pagemap_anon 即可观察到
```

> **注意**：`pagemap_anon` 是基于 CoW 副作用的**覆盖性判据，不是完美的真实写入 oracle**。例如 async page fault 的特定回退路径可能以 `FOLL_WRITE` pin 页面触发 CoW；ZERO_PAGE 等特殊页也需谨慎处理。因此它适合做 S2 脏集的交叉覆盖检查，不应作为逐页真实写入的绝对标准。

#### `soft-dirty 标脏` 的时间窗口与性能代价

```mermaid
stateDiagram-v2
    [*] --> Armed: clear_refs(4)
    Armed: 全部 PTE soft-dirty=0 且重新写保护
    Armed: MMU notifier 覆盖整个进程地址范围
    Armed: KVM 清掉全部 Stage-2 页表项（unmap）并刷 TLB
    Armed --> Dirty: 页面写入触发 Stage-2 / host 写 fault
    Dirty: PTE soft-dirty=1
    Dirty --> Harvest: 读取 pagemap bit 55
    Harvest --> Armed: 下一轮 clear_refs(4)
```

`clear_refs(4)` 不只是清零一个 bit，它还对 PTE 写保护并通过 MMU notifier 通知 KVM，可能导致 Stage-2 映射失效，使 Commit 后即便是只读访问也可能触发重建 Stage-2 映射的开销（具体行为取决于内核/KVM 的 MMU notifier 路径）。ARM64 因未启用 `HAVE_ARCH_SOFT_DIRTY`，无法在 S1 使用该机制，但这**不代表 ARM64 的 KVM S2 dirty log 不能逐轮写出增量**。

---

### 4.2 KVM S2 标脏：KVM dirty bitmap + VMM `AtomicBitmap`

启用 KVM dirty logging 后，KVM 对需要跟踪的 Stage-2 映射实施写保护。vCPU 第一次写入触发 Stage-2 permission fault，KVM 置位 dirty bitmap 并恢复写权限。

```mermaid
flowchart TB
    subgraph CPU["vCPU 写入"]
        G["guest 指令写 RAM"] --> F["KVM Stage-2 fault"]
        F --> KB["KVM memslot dirty bitmap"]
    end
    subgraph DEV["VMM 设备模拟写入"]
        RX["virtio-net / vsock RX"]
        BLK["virtio-blk 读盘"]
        RX --> VM["写 guest RAM 的 HVA"]
        BLK --> VM
        VM --> VB["VMM AtomicBitmap"]
    end
    KB --> OR["按页粒度 OR 合并"]
    VB --> OR
    OR --> SNAP["本轮可收割的 dirty set"]
```

#### 为什么需要 VMM `AtomicBitmap`？（以 virtio-net RX 为例）

VMM 设备后端通过 HVA 直接写入 guest RAM，不会经过 KVM Stage-2 fault。常规 `GuestMemory` 写接口可通过 `vm-memory` 的 bitmap 自动标脏；绕过常规接口（如裸指针或 `readv`）的路径必须显式标脏：

```mermaid
sequenceDiagram
    participant FE as guest virtio-net frontend
    participant Q as guest virtqueue
    participant BE as VMM virtio-net backend
    participant TAP as host tap
    FE->>Q: 提交 RX buffer 描述符（IPA）并 kick
    TAP->>BE: 收到网络包
    BE->>Q: 读取描述符，将 IPA 映射到 HVA
    BE->>BE: readv 将包写入 guest RAM
    BE->>BE: 对实际写入范围标记 AtomicBitmap
    BE->>Q: 更新 used ring 并通知 guest
```

*(注：TX 方向 VMM 仅读取 payload，不因读取而标脏；但对 used ring、状态字段的写入仍属 VMM 写，需由写接口或显式标脏覆盖。)*

#### S2 标脏的几种形式

S2 标脏都是让 KVM 在 Stage-2 记录 vCPU 的写，但内核提供了几种不同的收割方式，差别主要在收割之后是否把页面重新写保护。基于写保护的 dirty log 靠 Permission Fault 发现写入：一页被记录为脏之后 KVM 会恢复它的写权限，之后的写不再 fault，也就不会被再次记录；要让这一页能记录下一轮的写入，必须再把它写保护一次。几种形式的区别就在于这一步由谁、在什么时候做。

| 形式 | 内核接口 | 怎样收割 | 收割后是否写保护 | Cube 是否使用 |
| :--- | :--- | :--- | :--- | :--- |
| legacy dirty bitmap | `KVM_GET_DIRTY_LOG` | 一次调用完成读位图、清位、写保护、TLB flush | 是，绑定在 GET 里，每次 GET 都做 | 热迁移在未启用 manual 模式时使用 |
| manual dirty log | `KVM_ENABLE_CAP(KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2)`，配合 `KVM_GET_DIRTY_LOG` 和 `KVM_CLEAR_DIRTY_LOG` | GET 只读位图；CLEAR 单独发出 | 由 VMM 决定：发 CLEAR 时按位图只写保护指定页，不发就不写保护 | **是**，快照默认使用 |
| dirty ring | `KVM_CAP_DIRTY_LOG_RING` | vCPU 把脏页写进 per-vCPU 环形缓冲区，VMM 消费 | 取决于 ring 模式 | 否。位图收割已经只需约 0.07 ms；ring 面向高频的迁移轮询，长时间运行的沙箱填满 ring 会触发 `KVM_EXIT_DIRTY_RING_FULL` 退出 |

HDBSS 不是另一种模式，而是 bitmap/ring 模式下 vCPU 侧标脏方式的硬件加速：写保护之后的页面保留 DBM，下一次写入由硬件直接把 WC 提升为 WD 并记录 IPA，不再依赖 Permission Fault。它不改变上表中的任何接口，详见 4.3 节。

#### Manual dirty log：分离 GET 与 CLEAR

Cube 选用的是 manual dirty log。`KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2` 允许把“读取位图”和“清位并重新武装”分离，避免 Pause 场景下无意义的重新武装：

| 操作 | 作用 | 是否改变 dirty 状态 |
| :--- | :--- | :--- |
| `KVM_GET_DIRTY_LOG` | 将 KVM dirty bitmap 读到用户态 | manual 模式下只读，不清位 |
| `KVM_CLEAR_DIRTY_LOG` | 清除指定 dirty bits，并重新写保护对应映射 | 是 |
| VMM `AtomicBitmap::get_and_reset()` | 取出 VMM 位图并清空已取出的位 | 是，作用于 VMM 位图；纯 host 用户态内存操作，不涉及 guest 内页表，不会 MMU notifier  unmap guest 页表，没有 TLB flush |

#### 状态分离：`fresh`、`accumulated` 与 `pending_vmm`

为了保证快照写入失败时可以安全重试、不丢脏页，必须区分三个状态：

- **`fresh`**：本轮收割到的新脏页（`KVM bitmap OR VMM bitmap`）。
- **`accumulated`**：自上次 restore 以来的累计并集（`incremental` 类型使用）。
- **`pending_vmm`**：VMM 位图已排空（drain）、但快照尚未提交成功时暂存的脏位，防止失败重试时丢失 VMM 写记录。

```mermaid
stateDiagram-v2
    [*] --> Dirty: vCPU / VMM 写入
    Dirty --> Harvested: GET KVM bitmap + drain VMM bitmap
    Harvested --> Pending: 暂存 VMM dirty bits（pending_vmm）
    Pending --> WriteOK: 快照数据写入成功
    Pending --> WriteFail: 快照数据写入失败
    WriteFail --> Pending: 保留 pending，供重试
    WriteOK --> Clear: CLEAR KVM bitmap（逐轮 Commit）
    Clear --> Armed: 重新开始下一轮
    WriteOK --> Accumulated: 累计语义只合并，不 CLEAR
```

---

### 4.3 ARM64 HDBSS：KVM S2 标脏的硬件加速

HDBSS（Hardware Dirty State Tracking Structure）是 Arm `FEAT_HDBSS`。硬件可将 Stage-2 页面从 writable-clean 自动提升为 writable-dirty，并将变化记录到 per-vCPU HDBSS buffer，从而减少软件写保护 fault 进入 KVM 的次数。

**HDBSS 不会消除以下开销/需求：**

- VMM 设备模拟写的 `AtomicBitmap` 补标；
- `KVM_GET_DIRTY_LOG` 的用户态拷贝与 `KVM_CLEAR_DIRTY_LOG` 的清位/重新武装；
- buffer 满等条件触发的 VM exit；
- 外部 DMA 的独立 dirty tracking 需求。

#### 使能 HDBSS 后权限位的三态编码与 Buffer 机制

| 状态 | DBM | `S2AP[1]` | 含义 |
| :--- | ---: | ---: | :--- |
| **RO** | 0 | 0 | 只读；写入触发 permission fault |
| **WC** | 1 | 0 | writable-clean；硬件可在写入时自动提升状态 |
| **WD** | 1 | 1 | writable-dirty |

*（注：不使能 HDBSS 的话，S2AP[1] 才代表读写权限，DBM 无意义；使能 HDBSS 后 DBM 才代表 读写权限，S2AP[1] 代表脏位*

```mermaid
sequenceDiagram
    participant G as guest vCPU
    participant HW as HDBSS hardware
    participant BUF as per-vCPU HDBSS buffer
    participant K as KVM
    G->>HW: 写 WC 页面
    HW->>HW: WC → WD
    HW->>BUF: 记录 dirty entry
    Note over G,BUF: 后续写入不再为同一轮重复触发写保护 fault
    G->>K: VM exit
    K->>BUF: flush / 收割 entries
    BUF-->>K: IPA / dirty entries
    K->>K: 转换到 memslot dirty bitmap
```

#### 两代 HDBSS UAPI 差异（切勿混写）

```mermaid
flowchart TB
    subgraph OLD["Cube PR #13（OLK-6.6 接口）"]
        O1["用户态探测 capability 502<br/>(KVM_CAP_ARM_HW_DIRTY_STATE_TRACK)"]
        O2["通过 KVM_ENABLE_CAP 手动传入 buffer order"]
        O3["必须在 vCPU 创建后、运行前启用"]
        O1 --> O2 --> O3
    end
    subgraph NEW["上游 v6 patch series（2026-12-26）"]
        N1["随 KVM dirty logging 自动启停"]
        N2["KVM_CAP_ARM_HDBSS_BUFFER_SIZE 配置大小"]
        N3["per-vCPU buffer 按需分配 / VM exit flush"]
        N1 --> N2 --> N3
    end
    OLD -.->|"不同版本 / 不同 UAPI，不能混写"| NEW
```

#### DBM 与文件底 `MAP_PRIVATE` 的安全修复

在 HDBSS 三态编码中，DBM 参与表达 Stage-2 的可写状态。若在 `writable == false` 时也设置 DBM，可能绕过 host 侧原本需要发生的 CoW，导致 guest 写入共享的文件页，**破坏快照源数据的隔离**。

针对该问题的修复是 [KunpengSDK/kernel PR #1](https://gitcode.com/KunpengSDK/kernel/pull/1)（提交 `7571705ec`，`Fixes: bd6106e348d7`），将 DBM 置位条件收紧为 `logging_active && writable`。这也是 Cube PR #13 列出的合入前提。

---

## 5. 正确性边界与性能考量

1. **外部 DMA 边界**：VFIO、vDPA、vhost-user 等设备的外部 DMA 既不经过 Stage-2 写 fault，也不经过 VMM 用户态写入点。Cube 通过配置门禁在此类场景下禁用 S2 增量标脏。需要强调，**回退到 Host S1 标脏同样看不到外部 DMA**。
2. **THP、hugetlb 与 Stage-2 block mapping 不是一回事**：
   - `PR_SET_THP_DISABLE` 仅影响 VMM 进程层面的透明大页（THP）。
   - 显式 hugetlb / per-zone hugepage 配置不会因关闭 THP 而消失。
   - KVM Stage-2 映射粒度受内核页表与 dirty tracking 约束，不能仅凭关闭 VMM THP 就断言 Stage-2 大页拆分开销已消除。
3. **性能数据**：[PR #2567](https://github.com/TencentCloud/CubeSandbox/pull/2567) 所响应的 [issue #2560](https://github.com/TencentCloud/CubeSandbox/issues/2560) 在 x86 上做了一组完整对照，可以用来说明各项开销的来源和量级。

测试环境：AMD EPYC 9K65（32 vCPU、61 GiB），Linux 6.6.117（`kvm_pvm`，`THP=never`），本地 XFS；沙箱 2 vCPU / 2048 MiB，从 fast-restore（`MAP_PRIVATE`）模板恢复。对比四种模式：

- `baseline`：匿名页扫描标脏 + soft-dirty 标脏，即 S1 标脏；
- `kvm_standard`：标准 `KVM_GET_DIRTY_LOG`；
- `kvm_manual_protect`：本 PR 的 S2 标脏；
- `kvm_lazy`：第一次 Commit 之后才启用 S2 标脏。

**实验 1：不打快照时的 guest 运行开销（3 轮均值）**

| 模式 | 1 GiB 顺序冷写 | 1 GiB 顺序读 | KVM exits / `pf_fixed` | 512 MiB 随机冷写 | 纯 CPU |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 1818.3 ms | 3.1 ms | 811,707 / 535,672 | 558.1 ms | 379.5 ms |
| `kvm_standard` | 1796.8 ms | 3.0 ms | 810,561 / 535,133 | 552.6 ms | 381.0 ms |
| `kvm_manual_protect` | 1803.3 ms | 3.0 ms | 811,005 / 535,102 | 565.0 ms | 380.1 ms |
| `kvm_lazy` | 1801.3 ms | 3.1 ms | 810,764 / 535,129 | 555.5 ms | 379.4 ms |

结论：开启 S2 标脏后 guest 运行没有可测量的回归，VM exit 次数和缺页次数与 S1 相同。

**实验 2：多轮 Commit（每轮读 256 MiB 未触碰内存、覆写 32 MiB 热数据，第 2～6 轮均值）**

| 模式 | 读 256 MiB 未触碰内存 | 写 32 MiB 热数据 | KVM exits / `pf_fixed` | VMM 扫描或取位图 | VMM 清位 | VMM 跟踪合计 | 含磁盘 I/O 的 VMM 总耗时 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 141.01 ms | 18.73 ms | 101,501 / 88,364 | 12.71 ms | 8.12 ms | 20.83 ms | 27.28 ms |
| `kvm_standard` | 0.98 ms | 15.96 ms | 22,512 / 15,175 | 0.46 ms | 0（含在 GET 里） | 0.46 ms | 16.92 ms |
| `kvm_manual_protect` | 0.95 ms | 17.06 ms | 23,751 / 15,915 | 0.056 ms | 0.420 ms | 0.48 ms | 12.25 ms |
| `kvm_lazy` | 0.93 ms | 17.52 ms | 23,336 / 15,567 | 0.059 ms | 0.415 ms | 0.47 ms | 10.60 ms |

结论：S1 标脏下 `clear_refs(4)` 让 Commit 后读未触碰内存慢约 150 倍，VM exit 多约 4.4 倍；VMM 的跟踪开销从 20.83 ms 降到 0.48 ms，约 44 倍。

**实验 3：Pause 的脏页收割耗时（按脏页集合大小，3 轮均值）**

| 脏页集合 | `baseline` 匿名页扫描标脏 | `kvm_standard` | `kvm_manual_protect` |
| :--- | ---: | ---: | ---: |
| 16 MiB | 4.853 ms | 0.432 ms | 0.075 ms |
| 256 MiB | 7.446 ms | 2.634 ms | 0.069 ms |
| 768 MiB | 12.516 ms | 7.791 ms | 0.075 ms |

5 个沙箱同时 Pause（各 256 MiB 脏页）：`baseline` 平均 6.570 ms，`kvm_standard` 2.395 ms，`kvm_manual_protect` 0.076 ms（最大 0.087 ms）。

结论：manual 模式下 Pause 只拷位图，耗时与脏页多少无关，约 0.07 ms；768 MiB 时比 S1 标脏快约 167 倍，比标准 KVM 接口快约 104 倍。它只占 Pause 总耗时的一小部分：768 MiB 时写快照文件约 90 ms，是下一个瓶颈。

> 以上均为 x86（PVM）环境的数据，ARM64 没有对照测量。扫描类开销（pagemap 读取、页表遍历、位图拷贝）的性质与架构无关，量级可以参考；fault 类开销（缺页次数、VM exit 成本）在 ARM64 上会随内核和硬件不同而变化，需要实测。ARM64 上目前只有一块无 HDBSS 硬件的板子上的 S2 标脏功能验证（1 GiB 客户机的增量快照收割了 163.8 MiB，`soft-dirty` 每轮只有 45～91 个脏页），没有 S1 与 S2 的对照数据，也没有 HDBSS 的端到端数据。因此在 ARM64 上只描述减少了哪一类 fault，不给出加速倍数。

---

## 6. 范围、证据边界与参考资料

### 6.1 证据边界

- **Cube 侧**：本文基于 [KunpengSDK/CubeSandbox PR #13](https://gitcode.com/KunpengSDK/CubeSandbox/pull/13)（8 个提交，尚未合入上游 `master`）。其中 S2 标脏（manual dirty-log）部分另见上游 [PR #2567](https://github.com/TencentCloud/CubeSandbox/pull/2567) 与 [issue #2560](https://github.com/TencentCloud/CubeSandbox/issues/2560)。
- **内核侧**：依赖 openEuler kernel [PR 15754](https://gitee.com/openeuler/kernel/pulls/15754) 的 HDBSS 特性及合入前提 [KunpengSDK/kernel PR #1](https://gitcode.com/KunpengSDK/kernel/pull/1)。
- **上游参考**：HDBSS 上游讨论见 [LWN](https://lwn.net/Articles/1097350/)；2026-12-26 的 v6 patch series 见[邮件列表 cover letter](https://lore-kernel.gnuweeb.org/lkml/20261226080223.1666764-1-zhengtian10%40huawei.com/T/)。

### 6.2 Cube PR #13 提交列表

| Commit | 内容 | 链接 |
| :--- | :--- | :--- |
| `02ff7692` | 引入 KVM manual dirty-log 用于增量快照 | [02ff7692](https://gitcode.com/AkiraZheng/CubeSandbox/commit/02ff7692fc8a7a1a96d7f420f601ae911a13cdcd) |
| `f39b7dd7` | virtio-net / vsock RX 补标，外部 DMA 门禁 | [f39b7dd7](https://gitcode.com/AkiraZheng/CubeSandbox/commit/f39b7dd7954a69124e0ccf3d119c5cf80208fdbf) |
| `b10c9339` | 隔离热迁移与快照 dirty-log 所有权 | [b10c9339](https://gitcode.com/AkiraZheng/CubeSandbox/commit/b10c93394facfa0ef0041720d8045f2cac08aa09) |
| `9278e333` | `pagemap_anon` 与 manual dirty-log union 交叉校验 | [9278e333](https://gitcode.com/AkiraZheng/CubeSandbox/commit/9278e33370b1ffb5bb09949cdfcdefc9e581ee2d) |
| `59278883` | 错误路径保留 VMM 脏位、CLEAR 位图校验、per-zone hugepage 门禁 | [59278883](https://gitcode.com/AkiraZheng/CubeSandbox/commit/592788832fc77063ff927638fc243954c4fc3214) |
| `2c270310` | ARM64 HDBSS 启用 | [2c270310](https://gitcode.com/AkiraZheng/CubeSandbox/commit/2c2703100e08928e1f235ff3e0bd873d25a35e83) |
| `37f30885` | 记录 manual dirty-log 快照写入字节数 | [37f30885](https://gitcode.com/AkiraZheng/CubeSandbox/commit/37f308852ac15b1afdb757c85978b36b02df316b) |
| `2353adc7` | S1 / S2 / HDBSS 模式与验证文档 | [2353adc7](https://gitcode.com/AkiraZheng/CubeSandbox/commit/2353adc788448864befc75287c678db0274dd74d) |

### 6.3 延伸参考

- [CubeSandbox 仓库](https://github.com/TencentCloud/CubeSandbox) | [分支 `arm64-hdbss-s2-dirty-log`](https://gitcode.com/AkiraZheng/CubeSandbox/tree/arm64-hdbss-s2-dirty-log)
- [Linux Soft-Dirty PTEs 文档](https://docs.kernel.org/admin-guide/mm/soft-dirty.html)
- [KVM API 文档](https://docs.kernel.org/virt/kvm/api.html)
- [rust-vmm/vm-memory](https://github.com/rust-vmm/vm-memory)
