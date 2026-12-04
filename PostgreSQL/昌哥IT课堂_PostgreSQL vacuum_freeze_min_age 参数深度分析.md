昌哥IT课堂|PostgreSQL vacuum_freeze_min_age 参数深度分析

你好,我是昌哥,进免费技术交流群或咨询加微信: rscpass

在 PostgreSQL 的日常运维里，vacuum 这一组参数属于"平时没人看、出事就是大事"的类型。它们安静地待在 postgresql.conf 的角落里，直到某天监控报表上跳出一个两亿多的事务年龄，或者业务突然报"数据库只读、无法写入"，运维才回过头来翻文档。而在这一组参数里，vacuum_freeze_min_age 是被误解最多的一个：有人把它当成"清理死元组的开关"，有人以为调到 0 就能"更安全"，也有人压根没注意到它的有效值会被另一个参数悄悄截断。

这篇文章只讲这一个参数。从它的存在性、机制、取值逻辑，到优化建议、避坑清单，再到一套可以直接抄走的生产基线配置。全程不用表格和图片，只把话说清楚。

一、先确认：这个参数确实存在

vacuum_freeze_min_age 是 PostgreSQL 真实存在的配置参数，在官方文档的 Vacuuming（清理）章节中。从 9.x 时代一路保留到今天的 17、18、19 文档，位置和语义都没有变过。它的几个关键属性如下。

默认值：50000000，也就是 5000 万事务。

取值范围：0 到 10 亿（1000000000）。

参数上下文：user 级，意味着既可以在 postgresql.conf 里改，也可以在会话里用 SET 临时改。

生效方式：reload 即可，不需要重启实例。

它还有一个孪生兄弟 vacuum_multixact_freeze_min_age，默认 500 万，负责多事务 ID（MultiXact）一侧的同一件事。这两个参数经常被一起提起，但很多人只调了前者，忘了后者。

二、它到底在控制什么

要理解这个参数，得先理解 PostgreSQL 为什么需要"冻结"。

PostgreSQL 的事务 ID 是 32 位的，上限大约 21 亿。用完之后必须回绕，从头开始复用。问题在于：一旦回绕，那些"很久以前"的事务 ID 在数值上会看起来比"现在"更大，行的可见性判断就会彻底错乱。为了避免这种灾难，PostgreSQL 引入了 FrozenTransactionId 这个特殊值，被冻结的元组，其 xmin 被写成这个值，语义上被视为比所有正常事务 ID 都老。冻结之后，这一行对任何事务都可见，不再需要去 pg_xact 里查它的事务提交状态，也不再需要担心回绕问题。

vacuum_freeze_min_age 定义的，就是"VACUUM 扫描到某个页面时，这一行的事务 ID 年龄要达到多少，才值得把它冻结"。

这里有一个关键区别，很多人栽在这上面：这个参数只影响"顺手冻结"，不决定"必须冻结"。

从 9.6 开始，visibility map 里多了一个 all-frozen 位。普通的一次 VACUUM，只扫描那些没有 all-visible 标记的页面；如果某个页面已经全是活元组、并且已经被标记为 all-visible，VACUUM 会整页跳过，哪怕页面上还躺着年龄很大的元组，也不会去冻结它。于是这些老元组会一直存在，直到 vacuum_freeze_table_age 触发一次"激进扫描"（aggressive vacuum），或者 autovacuum_freeze_max_age 触发强制 vacuum，才会被统一冻结。换句话说，你在 vacuum_freeze_min_age 上做的很多"优化"，在表已经全 visible 的情况下根本没有机会发挥作用。

三、三个参数的分工，必须一起看

vacuum_freeze_min_age 决定单页扫描时的冻结门槛。调小，冻结更积极，WAL 和脏页更多；调大，冻结更懒惰，把工作推给后面的机制。

vacuum_freeze_table_age 决定一张表的 relfrozenxid 年龄达到多少时，VACUUM 转为激进扫描——忽略 all-visible 标记，把所有该冻结的都冻结掉。默认 1.5 亿，会被静默限制为 autovacuum_freeze_max_age 的 95%。

autovacuum_freeze_max_age 是防回绕的最后一道闸门。一张表的 relfrozenxid 年龄达到这个值时，即使 autovacuum 被显式关闭，系统也会强行拉起 autovacuum 进程执行 anti-wraparound vacuum，而且这种 vacuum 不受 cost limit 约束。默认 2 亿，上限 20 亿。

三者是咬合关系：vacuum_freeze_min_age 的有效值会被静默截断为 autovacuum_freeze_max_age 的一半。默认 2 亿对应 1 亿的截断上限，所以 5000 万是安全的；但如果你把 autovacuum_freeze_max_age 调到 1 亿，min_age 的实际上限就变成 5000 万，你写的 8000 万就是不生效的。

四、默认 5000 万的取舍

为什么是 5000 万？这是"冻结太早"和"冻结太晚"之间算出来的经验值。

冻结太早的代价是明确的：冻结需要把页面弄脏、写 WAL、推高 checkpoint 压力。如果一行刚冻结完，第二天又被 UPDATE 掉了，这次冻结纯粹是白干。

冻结太晚的代价更隐蔽但更危险：老元组堆积，等到必须做激进扫描时，一次性扫描全表，IO 打满，长事务卡住 vacuum 推进，最后在某个凌晨触发强制 autovacuum，业务直接被拖垮。

5000 万大约相当于 2 亿强制阈值的四分之一，留出的余量足够应对"一次激进 vacuum 没跑完""autovacuum 被长事务阻塞几天"这类意外。这就是默认值的合理性所在。

五、参数优化建议，按场景分开看

第一类，常规 OLTP 库。保持 50000000，不要动。绝大多数生产库的瓶颈根本不在这个参数上，而在 autovacuum 的并发度、cost limit、长事务和复制槽。贸然调整只会带来新的不确定性。

第二类，高频更新的热点表。不要为了"早点冻结"把 min_age 调到很小。这类表的行刚冻结完马上又被改，冻结是无用功，还额外产生 WAL 和脏页。正确的做法是保持默认，把精力放在 autovacuum_vacuum_cost_limit 和 naptime 上，让清理跟得上更新速度。

第三类，只追加、极少更新的大表。比如日志表、流水表、时序数据、归档分区。这类表可以把 min_age 适度上调到 1 亿到 2 亿，减少每一次 vacuum 顺带冻结产生的 WAL 开销。前提是先确认 autovacuum_freeze_max_age 足够大，否则会被截断。对这类表更彻底的做法，是在维护窗口里做一次 VACUUM FREEZE，把 all-frozen 位一次性打满。

第四类，历史冷数据与只读分区。做一次 VACUUM FREEZE，之后尽量不再写入。冻结状态会一直保留在 visibility map 里，后续的 VACUUM 可以整页跳过，扫描成本接近于零。

第五类，批量导入或大批量 UPDATE 之后。新写入的元组事务 ID 都很新，完全没有必要急着冻结。让它随年龄自然增长，交给 autovacuum 处理就好。

第六类，分区表。这一点常被忽略：pg_class.relfrozenxid 是按关系（也就是每个子分区）分别维护的，父表本身不做 vacuum 也不会被冻结。所以监控必须下沉到每个子分区，只看父表的年龄是一个彻底的盲区。

第七类，TB 级超大表。单次激进 vacuum 的耗时会非常可观。可以考虑把 autovacuum_freeze_max_age 抬高到 5 亿甚至 8 亿，换取更长的处理窗口；同时把 vacuum_freeze_table_age 设在这个值的 80% 到 90%，让常规 autovacuum 提前触发、把工作量摊薄，而不是等到强制 vacuum 一次性爆发。

六、避坑清单，这十条都值得记住

第一，全局设 0 是灾难。这意味着任何一次 vacuum 扫到的每一行都会被冻结，WAL 暴涨、页面频繁变脏、checkpoint 压力陡增。在热点表上这纯粹是浪费。只有极特殊的单表、一次性场景才值得这么干。

第二，"设了却不生效"。前面已经说过，min_age 的有效值被静默截断为 max_age 的一半。改完参数一定要用 pg_settings 查实际值，不要只看配置文件里写了什么。

第三，只盯 min_age，不看另外两个。真正决定"什么时候必须冻结"的是 table_age 和 max_age，min_age 只是"顺手"。三者不配合，单调一个没有意义。

第四，忘了 MultiXact 这一侧。行锁竞争激烈的系统——大量 SELECT FOR UPDATE、外键检查、行级锁——MultiXact ID 消耗很快，同样会触发 anti-wraparound。vacuum_multixact_freeze_min_age 和 autovacuum_multixact_freeze_max_age 要一起看。

第五，把冻结当成垃圾回收。冻结不回收任何空间，它只是把 xmin 换成一个特殊值。空间回收仍然依赖死元组清理和 FSM，两件事不要混为一谈。

第六，业务高峰期手动 VACUUM FREEZE 大表。这是全表扫描加大量 WAL，很容易把 IO 打满。放到维护窗口，或者用 cost limit 控制节奏。

第七，想用 pg_resetwal 解决年龄问题。那是数据损坏后的最后手段，风险极高，绝对不能当成常规运维方案。

第八，忽略长事务和失效复制槽。长事务、长期不推进的复制槽、备库的 hot_standby_feedback，都会把 vacuum 的可回收点钉死。参数调得再漂亮，vacuum 推进不了也是白搭。

第九，用 9.4 之前的老经验。在老版本里，冻结会重写整张表，代价和现在完全不同；9.4 之后是原地修改 xmin 并写 WAL，成本模型已经变了。

第十，升级迁移前不做年龄评估。pg_upgrade 会把 relfrozenxid 原样带过去，迁移前先看一眼最老那个库的年龄，别把风险搬到新机器上。

七、生产环境最佳配置建议

下面这套是可以直接抄的基线，按中等规模 OLTP 库来给。

autovacuum = on
autovacuum_max_workers = 3 到 6，按 CPU 核数和表数量定
autovacuum_naptime = 15s 到 30s
autovacuum_vacuum_cost_delay = 2ms，12 版本以后这是默认值
autovacuum_vacuum_cost_limit = 1000 到 2000
autovacuum_freeze_max_age = 500000000，即 5 亿，小库可以留 2 亿，超大库可到 8 亿
vacuum_freeze_table_age = 400000000，约为 max_age 的 80%
vacuum_freeze_min_age = 50000000，保持默认
vacuum_multixact_freeze_min_age = 5000000，保持默认
autovacuum_multixact_freeze_max_age = 保持默认，或与 XID 侧按比例匹配

这套配置的思路一句话概括：min_age 不动，把 max_age 抬高留出缓冲，把 table_age 压在 max_age 之前，让激进 vacuum 由常规 autovacuum 平滑触发，而不是被强制 vacuum 突然打断业务。

有两点必须同时记住。第一，把 max_age 调大意味着 pg_xact 目录会保留更多文件、多占一些磁盘，回绕的风险窗口也相应变长，所以监控必须跟上，不能只调参数不建告警。第二，这些都是 user 级参数，用 ALTER SYSTEM 改完执行 pg_reload_conf() 即可，查 pg_settings 时 pending_restart 应该是 f。

八、怎么监控和验证

参数调完之后，必须能证明它有效。下面几条 SQL 可以直接拿去用。

库级年龄，这是最该每天看一眼的指标。
SELECT datname, age(datfrozenxid) AS xid_age, round(age(datfrozenxid)::numeric / 2000000000 * 100, 2) AS pct FROM pg_database ORDER BY xid_age DESC;

表级 Top 10，定位到底是谁在变老。
SELECT n.nspname, c.relname, age(c.relfrozenxid) AS xid_age, age(c.relminmxid) AS mxid_age FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace WHERE c.relkind IN ('r','m','t') AND n.nspname NOT IN ('pg_catalog','information_schema') ORDER BY xid_age DESC LIMIT 10;

确认参数的实际生效值，别被静默截断骗了。
SELECT name, setting, unit, context, pending_restart FROM pg_settings WHERE name LIKE '%freeze%';

维护窗口里观察一次冻结的实际效果。
VACUUM (VERBOSE, FREEZE) schema_name.table_name;

看正在跑的 vacuum 卡在哪一步。
SELECT pid, datname, relid, phase, heap_blks_total, heap_blks_scanned FROM pg_stat_progress_vacuum;

告警基线建议这样定：库级年龄达到 max_age 的 50% 提示，70% 告警，90% 必须当天处理；任何库接近 20 亿，意味着随时可能进入只读保护状态，属于最高优先级故障。

九、一句话总结

vacuum_freeze_min_age 不是一个"越调越安全"的参数，它的默认值已经替大多数人把账算好了。真正需要你动手的，是 max_age 与 table_age 之间的配合、autovacuum 的吞吐能力，以及那张每天都要扫一眼的年龄报表。参数是死的，事务年龄是活的，运维的价值就在于让后者永远不要逼近那条红线。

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
博客园: https://home.cnblogs.com/u/rscpass
知乎:https://www.zhihu.com/people/shukuinfo
掘金：https://juejin.cn/user/2801995051703454
百家号：https://author.baidu.com/home/1780697309880431

作者：阮胜昌
拥有:MySQL8.0 OCP、Oracle OCP、TIDB PCTA/PCTP/PCSD、Kingbase KCP,软考中级数据库系统工程师、RHCE7.0等行业认证
擅长主流数据库MySQL、Oracle、PostgreSQL的备份恢复,SQL调优、监控运维、故障应急处理等
可提供的技术服务：
1.数据库故障处理/疑难杂症远程支援
2.MySQL/PG/Oracle/SQLSERVER数据库技术服务 

欢迎关注我的博客:http://www.linuxmysql.com 一起学习新知识！
技能提升|培训认证|数据救援|运维保障  微信：rscpass

> （注：部分内容由豆包 AI 生成）