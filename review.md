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
你的理解是对的：
独立 dedicated proxy VM（专门一台机器只跑 cloud-sql-auth-proxy）不是必须的。
 
简单梳理几种模式：
 
1. Sidecar（K8s）：每个应用 Pod 里面附带一个 cloud-sql-proxy，应用连  127.0.0.1 。代理跟着应用实例一起扩缩，没有集中单点。
2. App VM 本地跑 proxy：业务 VM 上直接安装、启动 cloud-sql-proxy（bake 镜像预装，systemd 托管），业务进程连本机 localhost。同样不需要单独代理机。
3. 专用代理 VM（你们现在这个）：单独一台/一组 VM 只跑 proxy。业务流量先打到这台代理 VM，再转发到 Cloud SQL。它是一种架构选择，不是硬性要求。
 
 
 
什么时候大家会专门搭这台 dedicated proxy VM
 
- 统一出口审计、集中日志、统一管控 proxy 版本、统一 IAM 权限，所有业务走同一个代理池；
- 大量老旧应用不方便改镜像、不方便加 sidecar，不想在每台业务机部署 proxy；
- 想收敛对外连接，统一防火墙/网络策略。
 
代价：它变成一个转发层，要考虑扩容、高可用、监控这组代理 VM。
 
取舍对比
 
- 每一处（VM / Pod）自带 proxy：架构更分布式，扩缩自然；每一个 workload 自己的 IAM 身份；但 proxy 实例数量变多，版本、日志分散，运维面更大。
- 集中 dedicated proxy VM：运维集中；但是多一层跳转，要处理代理池的负载均衡和故障。
 
补充边界
 
不管是 sidecar、本地 VM 上跑、还是集中代理 VM，cloud-sql-proxy 的底层能力不变：它负责认证、打通到 Cloud SQL 的连接（私有 IP 路径或者代理隧道）。只要 workload 本身具备合法权限（IAM、网络可达），放在哪里跑 proxy 都可以。
 
一句话总结：不是技术上必须，是架构、运维策略上的选择。
 
如果你需要，我可以帮你对比一下这几种方案的风险和成本。

 