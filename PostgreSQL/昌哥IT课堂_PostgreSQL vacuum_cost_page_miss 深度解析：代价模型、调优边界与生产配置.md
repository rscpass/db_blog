PostgreSQL vacuum_cost_page_miss 深度解析：代价模型、调优边界与生产配置

你好,我是昌哥,进免费技术交流群或咨询加微信: rscpass

前段时间帮一个客户处理慢查询，业务 SQL 本身并不复杂，问题却出在 autovacuum 上：一张几千万行的核心表，dead tuple 长期清不掉，表膨胀到原体积的三倍，查询计划越来越差。翻配置时发现，有人在网上抄了一段“优化参数”，把 vacuum_cost_page_miss 从默认的 2 改成了 20，本以为能“降低 VACUUM 对磁盘的冲击”，结果 autovacuum 跑得更慢，膨胀更严重。

这个参数很典型：名字看起来像“磁盘页未命中成本”，但真正理解它在算什么、什么时候生效、调大调小分别会带来什么后果的人并不多。本文就把这笔账从头算清楚，再给出可以直接落地的生产配置建议。

一、先确认：这个参数确实存在，而且年纪不小

vacuum_cost_page_miss 是 PostgreSQL 的真实参数，不是某个分支或某个云厂商独有的东西。2004 年 PostgreSQL 引入基于代价的 VACUUM 延迟机制时，它就在这套模型里；从 9.6 到 18 的官方文档都能查到它，当前版本依然保留。

它唯一一次重要变化发生在 PostgreSQL 14：默认值从 10 降到了 2。官方给出的理由是，SSD 普及、内存容量增长以及索引清理顺序访问的改进，让“读一个不在 shared_buffers 里的页”相对“弄脏一个页”已经没有那么昂贵。PostgreSQL 12 则把 autovacuum_vacuum_cost_delay 的默认值从 20ms 降到了 2ms。

这两次默认值调整叠加在一起，意味着很多 2020 年以前写的调优文章已经过时。你如果还把 vacuum_cost_page_miss = 10 当成“默认值”抄进新集群，实际上是在旧语义上再加重节流。

还有一个容易误判的地方：PostgreSQL 18 把 VACUUM 相关参数从“Resource Consumption”一章移到了独立的“Vacuuming”一节。有人在旧页面里搜不到 vacuum_cost_page_miss，就以为参数被删了，其实只是文档结构调整。

检查当前实例的真实取值，最可靠的办法不是翻配置文件，而是查系统视图：

    SELECT name, setting, unit, context, source
    FROM pg_settings
    WHERE name LIKE 'vacuum%cost%';

这个参数是动态参数，修改后执行 pg_reload_conf() 即可生效，不需要重启。它也可以在会话级通过 SET 临时修改，适合手工维护时单独控制。它作用于 VACUUM 和 ANALYZE 两类操作，不只作用于 autovacuum。

二、它计算的不是磁盘 I/O，而是 shared_buffers 的一次未命中

理解这个参数，先要理解 PostgreSQL 的 VACUUM 代价模型。

VACUUM 每访问一个 8KB 的数据块，会根据自己的判断累加一个“代价分”：如果这个块已经在 shared_buffers 里，记 vacuum_cost_page_hit，默认 1 分；如果不在 shared_buffers 里，需要读进来，记 vacuum_cost_page_miss，默认 2 分；如果这个块在执行过程中被弄脏，还要再记 vacuum_cost_page_dirty，默认 20 分。

当累计分数达到 vacuum_cost_limit，默认 200 分，进程就睡眠 vacuum_cost_delay 指定的时间，然后清零计数，继续下一轮。睡眠时长不是机械地睡满一个固定值，而是按累计余额与 limit 的比例计算，最多不超过 delay 的 4 倍。文档也特别提示，某些持有关键锁的操作不能延迟，所以分数可能短暂冲高。

关键点在这里：所谓 miss，是“这个块不在 shared_buffers 中”，而不是“这次读一定落到了物理磁盘”。PostgreSQL 并不知道这次读是被操作系统 page cache 接住了，还是真的走了存储设备。只要 shared_buffers 里没有，就按 miss 计费。

所以 vacuum_cost_page_miss 是一个抽象的代理成本，不是实测 I/O 延迟，也不是 IOPS 计数器。它不会感知 NVMe 和机械盘的区别，不会感知云主机的 noisy neighbor，也不会感知 cgroup 的 io.max 限制。把它当成“磁盘性能开关”，是后续一系列误区的起点。

三、把账算清楚：每页 22 分，200 分能换多少 I/O

在默认配置下，一个不在 shared_buffers 里、并且会被弄脏的堆页，成本是 2 + 20 = 22 分；如果命中 shared_buffers，则是 1 + 20 = 21 分；单纯读一个索引页，通常只记 2 分。

按 vacuum_cost_limit = 200 计算，一轮大约只能处理 200 / 22 ≈ 9 个这样的堆页，也就是约 72KB。autovacuum_vacuum_cost_delay 默认 2ms，那么单个 worker 的理论吞吐上限大约是 72KB / 2ms ≈ 36MB/s。注意，这是“睡眠节奏决定的上限”，不是实际吞吐；真正的速度还会被 I/O 等待、锁、WAL、索引清理等因素拉低。

大表带索引时，VACUUM 往往还要做第二轮堆扫描，同一批页面会再次参与计费，实际能处理的页数还要打折。因此看到“几十 GB 的表跑了几个小时”，不要先怀疑磁盘，先把这笔账算一遍。

把 vacuum_cost_page_miss 从 2 调到 10，单页成本从 22 变成 30，涨幅约 36%。在 limit 不变的情况下，一轮只能处理约 6.7 个页，理论吞吐降到约 26.7MB/s，也就是慢了约 27%。这还没算第二轮扫描带来的放大效应。

这就是那位客户“越调越慢”的原因：他以为在保护磁盘，实际上是在给 VACUUM 加更重的刹车。

另一个容易被忽略的机制是预算共享。autovacuum 的 cost limit 是全局的，多个 worker 同时运行时，这个额度要按活跃 worker 数分摊。三个 worker 时，每个大致只有 200 / 3 ≈ 66 分；加到六个 worker，每个只剩 33 分。增加 worker 能让更多表被并行照顾，缩短排队时间，但不会让总 I/O 预算线性增长。每个 worker 反而会更频繁地睡眠。

再看环形缓冲。VACUUM 通过 Buffer Access Strategy 读取页面，vacuum_buffer_usage_limit 默认只有 2MB，也就是 256 个页。对一张远超 2MB 的表做顺序扫描，绝大多数页面都不在 shared_buffers 里，miss 会成为常态；而 dirty 的 20 分又始终占大头。默认值下，读成本只占单页成本的约 9%，写成本占约 91%。把 miss 调到 10，读成本占比升到 33%，总成本立刻涨三成多。这就是“只动了一个看起来很小的参数，VACUUM 却明显变慢”的数学原因。

四、七个最常见的坑

第一个坑，手工 VACUUM 时改了 page_miss，却没有启用延迟。vacuum_cost_delay 对管理员手工执行的 VACUUM 默认是 0，也就是关闭代价延迟。此时你把 page_miss 从 2 调到 50，也不会产生任何节流效果，只会让人误以为“参数没用”。要让它生效，必须在会话里设置一个非零的 vacuum_cost_delay。

第二个坑，把旧版本的 10 当成默认值。PG 14 以后默认是 2。照抄旧配置，相当于在新版本上额外增加了约 36% 的单页成本，VACUUM 更容易跑不完。

第三个坑，把 miss 当成物理读。shared_buffers 未命中但被操作系统缓存接住的情况非常常见，尤其在内存较大、shared_buffers 较小的实例上。此时计了 miss 的分，却未必有真实磁盘读。反过来，真正打满磁盘的可能是 checkpoint、脏页回写或业务查询，而不是 VACUUM。调错对象，越调越乱。

第四个坑，认为加 worker 就能加速。全局 cost limit 被分摊，worker 越多，单个预算越小。真正要提高总吞吐，应该同时提高 autovacuum_vacuum_cost_limit，而不是只加 autovacuum_max_workers。

第五个坑，把 page_miss 调到极端值。调到 50 甚至 100，VACUUM 可能长期跑不完，dead tuple 越积越多，表和索引膨胀，甚至逼近事务 ID 回绕红线；同时长事务、锁等待、WAL 堆积的风险都会上升。反过来调到 0，读页变成“免费”，VACUUM 可能突然放大 I/O，冲击业务查询。两种极端都不是“优化”，而是把风险从一个地方搬到另一个地方。

第六个坑，试图给单表设置 page_miss。autovacuum_vacuum_cost_delay 和 autovacuum_vacuum_cost_limit 可以作为表级存储参数覆盖，但 vacuum_cost_page_miss 不是表级参数。执行 ALTER TABLE ... SET (vacuum_cost_page_miss = ...) 会直接报错。它只能在实例级或会话级设置。

第七个坑，只盯着这一个参数，忽略 page_dirty 和 limit。很多场景下，真正决定 VACUUM 节奏的是 20 分的 dirty 成本和 200 分的总额度，page_miss 只是其中一小块。把 page_miss 调来调去，却不看 autovacuum 的触发条件、表级阈值、worker 数量和长事务，基本等于拧错了旋钮。

五、优化思路：先调总量，再调单价

调优的顺序应该是：先保证 autovacuum 能及时触发、能覆盖到所有表，再决定总 I/O 预算，最后才考虑单个页面的相对价格。

原因很简单：page_miss 是一个“单价”，它改变的是读与写在预算中的相对权重；limit 和 delay 才是“总量”和“节奏”。在绝大多数生产环境里，调整 limit 更直接、更可控，也不会改变代价模型对读写的相对判断。

举个等价关系的例子。默认 22 分一页、limit 200，和把 page_miss 调到约 4.4、limit 仍然是 200，前者的单页成本约 24.4，后者也约 24.4，节流效果接近。与其改 page_miss，不如直接把 limit 从 200 调到 180，语义更清楚，回滚也更容易。

只有在存储介质差异很大、读成本确实需要重新定价时，才值得动 page_miss。可以按下面的思路给起步值，再用监控校准：

全闪 NVMe、以 OLTP 为主，page_miss 保持 2，重点放在提高 limit 和合理增加 worker。

普通 SATA SSD，page_miss 可以保持 2，或者小幅调到 3 到 4，用来应对读延迟略高的情况。

机械盘或低 IOPS 的集中式存储，page_miss 可以设到 8 到 12，同时把 delay 调到 5ms 左右，避免瞬时吞吐过高。

云主机、网络块存储、存在明显 noisy neighbor 的环境，page_miss 可以设到 10 到 15，但仍要配合 cgroup 的 io.max 或云盘限速，不能只靠 PostgreSQL 自己的令牌桶。

这些数字是起点，不是教条。判断是否合适，不看“看起来专业”，而看三个结果：VACUUM 能否在可接受时间内完成，业务查询的 P95 延迟有没有明显抬升，磁盘利用率和 I/O await 是否长期贴着上限。

page_hit 一般保持 1，page_dirty 一般保持 20。dirty 代表的是回写成本，随意降低会让 VACUUM 更愿意弄脏页面，把压力推给 checkpoint；随意调高又会让 VACUUM 过度保守。除非你有明确的写缓存、电池保护和高吞吐存储，并且做过对比测试，否则不建议动它。

对于大表的手工维护，可以考虑在 PostgreSQL 16 及以上版本适当提高 vacuum_buffer_usage_limit，例如从默认 2MB 提到 8MB 到 32MB，让环形缓冲多容纳一些页面，减少重复 miss。但不要无脑拉满，它仍然会占用 shared_buffers，挤占业务缓存。维护窗口内还要配合 cgroup、ionice 或存储侧限速，避免 VACUUM 把 IOPS 吃干。

六、生产环境配置建议

下面给出一组以“稳定优先”为目标的基线。适用于常见 SSD 或 NVMe 的 OLTP 实例，不是唯一答案，重点是理解每个值的作用。

    autovacuum = on
    autovacuum_max_workers = 4
    autovacuum_naptime = 30s
    autovacuum_vacuum_cost_delay = 2ms
    autovacuum_vacuum_cost_limit = 400
    vacuum_cost_page_hit = 1
    vacuum_cost_page_miss = 2
    vacuum_cost_page_dirty = 20
    vacuum_cost_limit = 200
    vacuum_cost_delay = 0

解释一下这组值的逻辑。page_miss 保持 2，不人为增加读成本；autovacuum 的总额度从默认的 200 提高到 400，四个 worker 分摊后每个约 100，总的理论吞吐上限约 72MB/s，足以让大多数中型库的 autovacuum 跟上节奏；手工 VACUUM 的 delay 保持 0，默认不节流，适合维护窗口内尽快完成，如果要在业务高峰执行，再在会话里单独设置。

如果业务对延迟非常敏感，先把 autovacuum_vacuum_cost_limit 控制在 200 到 300，观察一周；如果 dead tuple 持续堆积、autovacuum 长期追不上，再逐步加到 400 或 600。不要一次翻倍，也不要同时改三四个参数。

机械盘或低 IOPS 存储，可以把 page_miss 设为 8 到 12，autovacuum_vacuum_cost_limit 保持 200 到 400，autovacuum_vacuum_cost_delay 调到 5ms。按默认 30 分一页估算，200 分的额度一轮约 6.7 页，5ms 对应的上限约 10.7MB/s，这个量级对机械盘更友好。维护窗口内如果要跑全库 VACUUM，建议在会话里显式设置 delay，而不是永久改全局。

写入非常频繁的大表，建议用表级参数单独加速，而不是把全局 page_miss 调低：

    ALTER TABLE orders SET (
      autovacuum_vacuum_cost_limit = 600,
      autovacuum_vacuum_cost_delay = 2
    );

这样只影响这一张表的 autovacuum 节奏，其他表仍按全局值运行。要注意，多张大表同时加速时，总的 I/O 仍然会叠加，必须配合磁盘监控和业务低峰期，不能只看单表是否变快。

小内存实例或共享主机，建议 page_miss 保持 2，autovacuum_vacuum_cost_limit 控制在 100 到 200，delay 设到 5ms 到 10ms。资源越紧张，越要避免 VACUUM 和业务争抢缓存与 IOPS。

数仓、批量导入、低峰维护场景，可以把 page_miss 保持在 2 到 4，把 limit 提高到 400 到 800，并在维护窗口内把 delay 降到 0 到 2ms。此时目标是尽快回收空间，而不是在线业务平稳，但依然要监控 checkpoint 频率和 WAL 生成量。

还有一条经常被忽略：ANALYZE 也走这套代价模型。大表统计信息更新慢，不一定是统计目标太高，也可能是代价延迟在节流。排查时要一起看。

七、怎么验证，怎么回滚

调参之前，先记录基线：这类表过去一次 autovacuum 跑了多久，dead tuple 的增长速度，业务 P95 延迟，磁盘利用率和 await，以及 pg_stat_progress_vacuum 里的扫描进度。没有基线，调完之后只能凭感觉。

查看当前值，用前面的 pg_settings 查询。观察运行状态，可以看 pg_stat_progress_vacuum 的 phase、heap_blks_total、heap_blks_scanned、heap_blks_vacuumed，以及 index_vacuum_count；也可以看 pg_stat_activity 中是否出现 VacuumDelay 等待事件，出现得越频繁，说明节流越明显。

想看单次 autovacuum 的耗时和 I/O 时间，把 log_autovacuum_min_duration 临时调到 1s 或 0，并确保 track_io_timing 打开，日志里会给出读写的耗时信息。连续观察 24 到 72 小时，重点看三件事：VACUUM 是否能在两次触发之间完成，表膨胀是否停止增长，业务延迟是否出现与 autovacuum 同步的尖刺。

每次只改一个变量。先改 limit，观察；确有存储介质差异，再改 page_miss。改完之后至少跨过一个业务高峰再下结论。

回滚要提前想好。用 ALTER SYSTEM 修改的参数写在 postgresql.auto.conf 里，可以用 ALTER SYSTEM RESET vacuum_cost_page_miss 恢复默认，再执行 pg_reload_conf()。云数据库控制台往往会覆盖配置文件，修改前先确认参数到底由哪一层管理，避免“改了本地的，控制台一重启又回去了”。

八、写在最后

vacuum_cost_page_miss 不是一个“调大就更安全、调小就更快”的开关。它描述的是 shared_buffers 未命中的相对价格，和真实磁盘性能隔着一层操作系统缓存；它只在代价延迟启用时生效；它还会和 page_dirty、cost_limit、worker 数量、环形缓冲一起，决定 VACUUM 的实际节奏。

对绝大多数现代硬件上的生产库，最稳妥的做法是保留默认值 2，把精力放在 autovacuum 的触发条件、worker 数量、总额度和表级策略上。只有当存储确实慢、读延迟确实高，并且你有基线、有监控、有回滚方案时，才值得去动这个“单价”。

参数调优的本质，不是把每一个值都改得更“激进”，而是让系统的行为可解释、可验证、可回滚。把账算清楚，比抄一段配置更重要。

字里行间，幸得你驻足品读。我是昌哥，欢迎关注与留言，共赴一场思想的碰撞。
技能提升|培训认证|数据救援|运维保障 找昌哥 微信：rscpass

-----------------------END-----------------------
各大平台都可以找到我：
————————————————————
公众号：昌哥知识星球
技术博客:http://www.linuxmysql.com
墨天轮：https://www.modb.pro/u/427810
CSDN ：https://blog.csdn.net/rscpass
51CTO: https://blog.51cto.com/u_16068254
博客园：https://home.cnblogs.com/u/rscpass
知乎:https://www.zhihu.com/people/shukuinfo
掘金：https://juejin.cn/user/2801995051703454
百家号:https://author.baidu.com/home/1780697309880431

作者：阮胜昌
拥有:MySQL8.0 OCP、Oracle OCP、TIDB PCTA/PCTP/PCSD、Kingbase KCP,软考中级数据库系统工程师、RHCE7.0等行业认证
擅长主流数据库MySQL、Oracle、PostgreSQL的备份恢复,SQL调优、监控运维、故障应急处理等
可提供的技术服务：
1.数据库故障处理/疑难杂症远程支援
2.MySQL/PG/Oracle/SQLSERVER数据库技术服务

欢迎关注我的博客:http://www.linuxmysql.com 一起学习新知识！
技能提升|培训认证|数据救援|运维保障  微信：rscpass

> （注：部分内容由豆包 AI 生成）