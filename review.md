```
一句话结论：
 
- ZST = Azul Zing System Tools，是 Azul Zing（Azure 上也会提供这个 Java VM）配套的内存管理工具包 。
- non‑ZST = 不装 ZST、直接靠现代 Linux 内核能力跑 Zing。
- “convert non‑ZST，以后不会支持 ZST”：就是迁移到无 ZST 模式；Azul 官方标记 ZST 废弃，终止支持窗口是 2027‑09‑01（之后不再更新、不排 bug），Azure 这边同步推这个迁移计划 。
 
ZST 是干嘛的
 
ZST 包含内核模块、 zing-memory  服务，用来提前划出一块独立的“Zing 内存池”，给 Zing 的 C4 垃圾收集器用：
 
- 早年内核不支持足够好的大页、内存预留，ZST 补上；
- 好处：支持超大堆（上限远高于 non‑ZST）、老系统上内存更稳；
- 代价：额外组件、要单独配置、升级要匹配内核、运维更重 。
 
non‑ZST 模式
 
从 Zing 19.07 开始支持：直接依托现代 Linux 内核（THP、大页等），不加载 ZST 内核模块、不配置独立 Zing 内存池，Zing 正常跑，C4 GC 不变。
限制：堆有上限（x86 默认 2800 GB 这类，看架构/分页）；老内核/老 OS 可能跑不了 non‑ZST。
 
迁移含义
 
 convert to non-ZST  的动作一般是：
 
1. 确认 VM 内核、OS 版本满足 non‑ZST 准入；
2. 停掉 Zing 应用；
3. 卸载 ZST 包、移除  zing-memory  配置；
4. 启动 Zing，不再依赖 ZST 预留内存；
5. 压测验证堆、延迟、GC 表现。
 
特殊例外：如果你的业务必须超过 non‑ZST 堆上限、或者跑在很老 OS，需要单独评估兜底方案，不能直接切。
 
补充：Azure 只是运行载体，规则源头是 Azul Zing 的 deprecation 策略。
 