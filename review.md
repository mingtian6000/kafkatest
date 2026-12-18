```
ZST 到底是什么

ZST = Zing System Tools，是 Azul（做 Zing JVM / Azul Prime 那家公司）提供的一套内核辅助组件。

它的核心作用是给 Azul Prime JVM 里的 C4 垃圾回收器做支撑。C4 这个 GC 算法有个特点：大量依赖内存重映射（memory remapping），通过 Load Value Barriers（LVB）机制工作。

为什么 Non-ZST 下要开 THP

关键点在这里 👇

当 ZST 不可用时，就没法做大批量的内存 remap，否则会引发大量 TLB flush（TLB 刷新）。

作为补偿，如果 SHMEM-THP 可用，Prime 会用 SHMEM-THP 来实现 multi-mapping，从而改善性能。

翻译成人话：

有 ZST：C4 GC 通过 ZST 提供的内核能力高效做内存重映射，TLB 开销小

没 ZST（Non-ZST）：这条路没了，大批量 remap 会疯狂触发 TLB flush， GC 停顿飙升

补救办法：启用 Shared Memory THP（SHMEM-THP），让内核用 2MB 大页做 multi-mapping，用大页的 TLB 覆盖能力抵消 remap 带来的 TLB flush 压力

所以你看到的那套 THP 配置，本质是用 Linux 内核的透明大页机制，去替代 ZST 原本提供的那层内核辅助。这是一条降级路径，不是"优化项"。

为什么还要配 defrag 那些值

THP 启用后还有个坑就是碎片整理（defrag）：

如果  defrag=always ，内核分配不出 2MB 连续页时会阻塞当前线程做内存压缩，GC 线程被卡住 = 应用停顿

所以通常会把 defrag 调成  defer  /  madvise  这类不阻塞的策略：拿不到大页就先用 4KB 页顶着，让后台线程慢慢整理

这也解释了为什么文档里 THP 是一“堆”值而不是一个开关——enabled 管“要不要用大页”，defrag 管“拿不到大页时的策略”，两个维度分开调才能在 Non-ZST 下既享受大页好处、又不引入新的延迟尖刺。

一点补充

顺带说下你之前看到的 Azure 文档里也有  transparentHugePageEnabled  /  transparentHugePageDefrag  这两个字段——那是 AKS 节点层的通用 THP 开关，跟 Azul ZST 是两码事，只是恰好都在调 Linux THP，别混淆。你现在这个场景跟 Azure 没关系，是 Azul Prime JVM 的迁移/部署配置问题。