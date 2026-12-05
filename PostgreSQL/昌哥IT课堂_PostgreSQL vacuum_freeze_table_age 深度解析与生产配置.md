# PostgreSQL vacuum_freeze_table_age 深度解析：冻结机制、调优避坑与生产配置

你好,我是昌哥,进免费技术交流群或咨询加微信: rscpass

## 一、先说结论：参数存在，而且一直保留到 PostgreSQL 18

很多同学查这个参数时，会被两种说法搞混：一种说它是控制 autovacuum 的，另一种说新版本已经把它废弃了。实际情况是，vacuum_freeze_table_age 在 PostgreSQL 9.x、10 一直到 18 的官方文档里都能查到，默认值是 1.5 亿（150 million）个事务，允许范围是 0 到 20 亿。它没有被移除，也不是某个分支独有的参数。

它的定位很明确：决定一次 VACUUM 是否要对表做 aggressive scan（激进扫描），从而推进 pg_class.relfrozenxid。它不负责启动 autovacuum，也不负责回收死元组。把这一点分清，后面的调优才不会跑偏。

## 二、XID、冻结和 relfrozenxid：参数背后的三条线

PostgreSQL 的每一行都有一个插入事务号 xmin。事务号是 32 位的，总量看起来很大，但系统必须留出安全余量，实际可用的安全区间大约在 20 亿级别。一旦最老的事务号逼近回卷点，数据库会先告警，再拒绝新的写事务。所以 PostgreSQL 必须定期把足够老的行标记为“已冻结”，让这些行不再依赖具体的事务号判断可见性。

每张表的 pg_class.relfrozenxid 记录着这张表里最老的未冻结事务号。VACUUM 扫描并冻结完所有可能含未冻结 XID 的页面后，才会把 relfrozenxid 往前推。数据库级的 pg_database.datfrozenxid 又是所有表中最老的那个值。整个集群的回卷风险，最终就盯在这条线上。

这里有个关键细节：普通 VACUUM 为了省 I/O，会借助 visibility map 跳过 all-visible 的页面；只有 aggressive scan 才会去扫那些 all-visible 但尚未 all-frozen 的页面。也正因为如此，只有 aggressive scan 才能真正把 relfrozenxid 推进到位。冻结不是“顺手做一下”的动作，而是一次有明确边界和代价的全表级检查。

## 三、三个年龄参数的分工

理解 vacuum_freeze_table_age，不能只盯着它一个。它和另外两个参数是一条链上的三个节点。

vacuum_freeze_min_age 决定“多老的行才可以被冻结”，默认 5000 万。行不够老，VACUUM 就算扫到了也不会冻，避免刚冻完就被更新，白做无用功。

vacuum_freeze_table_age 决定“什么时候做一次彻底扫描”，默认 1.5 亿。官方文档写得很清楚：当距离上一次这样的扫描已经过去的事务数，超过 vacuum_freeze_table_age 减 vacuum_freeze_min_age 时，所有 all-visible 但未 all-frozen 的页面都会被扫描。按默认值计算，这个周期大约是 1 亿个事务。

autovacuum_freeze_max_age 则是安全底线，默认 2 亿。表的 relfrozenxid 年龄一旦超过它，系统会强制拉起 autovacuum 做防回卷清理，即使 autovacuum 被关闭也会启动。它只能在服务启动时设置，单表可以通过存储参数调小，但不能调大超过全局值。

三者之间的关系可以这样记：freeze_min_age 管“冻多老的行”，freeze_table_age 管“何时全表检查”，freeze_max_age 管“何时必须抢救”。前两个是主动维护，最后一个是兜底。

还有一个容易被忽略的限制：vacuum_freeze_table_age 的实际上限是 autovacuum_freeze_max_age 的 95%。默认配置下，即使你把它写成 3 亿，实际生效的也只有 1.9 亿。官方留下这 5% 的余量，是为了让定时 VACUUM 或普通 autovacuum 有机会在防回卷 autovacuum 启动之前，先把表冻结掉。

从 PostgreSQL 14 开始，又多了 vacuum_failsafe_age，默认 16 亿。它是最后一道保险：当年龄逼近危险区，VACUUM 会不再理会成本延迟，跳过非必要的索引清理，全力避免集群进入只读状态。这个参数平时不用动，但要知道它的存在，不要把 autovacuum_freeze_max_age 设得离它太近。

多事务 ID 还有一套平行的参数：vacuum_multixact_freeze_table_age、vacuum_multixact_freeze_min_age、autovacuum_multixact_freeze_max_age。行锁、外键检查都会产生 multixact，XID 管得好，不代表 MXID 就没问题，生产上要一起看。

## 四、一次 aggressive VACUUM 的真实代价

普通 VACUUM 只扫“可能有死元组”的页面，目标是回收空间；aggressive scan 则要把所有可能含未冻结 XID 的页面都过一遍，目标是冻结和推进 relfrozenxid。两者的工作量不在一个量级。

代价主要落在三处。第一是读 I/O，大表可能要扫几十 GB 甚至上百 GB；第二是 WAL，冻结页面、设置可见性信息都会产生日志；第三是时间，即使不阻塞业务读写，一次完整扫描也可能跑几十分钟到几个小时。VACUUM 本身持有的是 ShareUpdateExclusiveLock，不会挡住普通的 INSERT、UPDATE、DELETE，但最后的 truncate 阶段会短暂申请 AccessExclusiveLock，碰上长事务就会排队。

PostgreSQL 9.4 之后，冻结可以在原地完成，不再需要重写整张表，激进扫描的成本更多落在扫描和 WAL 上。较新的版本还引入了 eager freezing，让普通 VACUUM 顺手冻结一部分页面，把工作量摊开；但 relfrozenxid 的真正推进，仍然依赖一次完整的、覆盖所有未冻结页面的扫描。这一点没有变。

所以，调这个参数的本质，是在“扫描频率”和“单次扫描成本”之间做平衡。调得太低，大表被反复全扫，I/O 和 WAL 吃不消；调得太高，防回卷 autovacuum 突然启动，业务低峰也可能被拖成高峰。

## 五、先量化，再谈调参

参数没有绝对的“最佳值”。同样是 1.5 亿，对一天消耗 1 万 XID 的库是几十年，对一天消耗 1 亿 XID 的库只有一天半。先测消耗速度，再决定动不动。

先确认当前配置和生效来源：

SHOW vacuum_freeze_table_age;

SELECT name, setting, unit, context, source
FROM pg_settings
WHERE name IN ('vacuum_freeze_table_age','vacuum_freeze_min_age','autovacuum_freeze_max_age','vacuum_failsafe_age');

再看哪些表的年龄最老：

SELECT n.nspname AS schema_name,
       c.relname,
       age(c.relfrozenxid) AS xid_age,
       mxid_age(c.relminmxid) AS mxid_age,
       c.relpages,
       c.relallfrozen
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r','m','t')
ORDER BY age(c.relfrozenxid) DESC
LIMIT 20;

数据库级别的年龄也要看：

SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;

如果怀疑单表加过存储参数，可以这样查：

SELECT relname, reloptions
FROM pg_class
WHERE reloptions IS NOT NULL
AND reloptions::text LIKE '%freeze%';

每天固定时间采一次年龄，连续采一周，用差值除以天数，就是这套库的 XID 消耗速度。再结合表的 relpages 和 relallfrozen，推算一次 aggressive scan 大概要扫多少页面。这个估算比拍脑袋定 1.5 亿还是 5 亿可靠得多。

同时打开 log_autovacuum_min_duration，观察 autovacuum 日志里的耗时、扫描页面数、冻结页面数；必要时在低峰对大表执行 VACUUM (VERBOSE, ANALYZE)，看 relfrozenxid 到底有没有推进。若日志里频繁出现 anti-wraparound autovacuum，或者年龄长期在 10 亿以上，才说明参数需要介入。

## 六、优化建议：三类场景，三种思路

### 1. 普通 OLTP：默认值通常够用

大多数中小规模 OLTP 实例，保持 autovacuum_freeze_max_age 为 2 亿、vacuum_freeze_table_age 为 1.5 亿、vacuum_freeze_min_age 为 5000 万，是没有问题的。默认组合下，激进扫描大约每 1 亿事务发生一次，距离 2 亿的强制防回卷线还留有 1 亿的缓冲。

如果 XID 年龄增长很慢，一年都到不了 1.5 亿，不要为了“看起来专业”去改参数。改大只会让冻结周期变长、pg_xact 变大；改小只会增加全表扫描次数，收益很有限。

真正需要动的，是高写入、年龄增长快、且大表多的实例。可以按比例把 autovacuum_freeze_max_age 和 vacuum_freeze_table_age 一起抬高，例如 max 设 5 亿、table_age 设 4 亿到 4.5 亿，冻结周期从 1 亿拉长到 3.5 亿左右。代价是 pg_xact 从默认的约 50MB 增加到约 125MB，这个代价通常可以接受。前提是备份、监控和磁盘空间都能跟上。

### 2. 大表、冷表、只插入表：把周期拉长，但方法不同

历史表、归档表、很少更新的超大表，最怕的是每隔一段时间被防回卷 autovacuum 全扫一遍，扫完又没什么可回收的。这类表可以把 autovacuum_freeze_max_age 提到 10 亿到 15 亿，vacuum_freeze_table_age 取它的 90% 左右，把强制全扫的间隔拉长。2 亿事务对应的 pg_xact 大约是 50MB；20 亿对应约 500MB，若开启 track_commit_timestamp，pg_commit_ts 还可能涨到 20GB 量级，这笔账要先算。

只插入、几乎不更新也不删除的表，思路要反过来。官方文档明确建议，这类表可以调低 autovacuum_freeze_min_age，让普通 autovacuum 在扫到新插入的行时就把它们冻掉，避免年龄一路堆到 1.5 亿才集中处理。把单表的 autovacuum_freeze_min_age 设到 1000 万到 2000 万，往往比单纯抬高 vacuum_freeze_table_age 更有效。一个管“何时全扫”，一个管“扫到时冻多老的行”，两者配合，才能把年龄压平。

### 3. 分区表：把参数下放到叶子分区

分区表的每个分区都有自己的 relfrozenxid 和 relminmxid，年龄是分别计算的。全局的 autovacuum_freeze_max_age 对所有分区生效，但 autovacuum_freeze_table_age 可以通过存储参数下放到具体的叶子分区。

热分区、当前写入分区，按默认或略低的阈值走，保证冻结及时；冷分区、历史分区，可以抬高阈值，减少全扫；只插入的分区，调低 autovacuum_freeze_min_age，让普通 vacuum 尽早冻结。需要注意的是，分区父表不支持这些存储参数，必须落到具体的叶子分区上，写错对象不会报错，但也不会生效。

### 4. 配合调度，而不是只改参数

冷表和大表可以在业务低峰安排一次 VACUUM (FREEZE)。FREEZE 选项会把这一次命令的 vacuum_freeze_min_age 和 vacuum_freeze_table_age 都当成 0，等于强制做一次完整冻结，适合在维护窗口里把年龄一次性压下去。不要在业务高峰对大表直接跑，否则 I/O、WAL 和复制延迟会一起上来。

另外，autovacuum 能不能在合理时间内跑完，比阈值本身更重要。autovacuum_max_workers 太小、cost delay 太保守、长事务太多，都会让一次 aggressive scan 拖上几个小时。扫描没结束，年龄还在涨，参数调得再漂亮也没用。

## 七、避坑：十个最容易踩的坑

第一，只改 vacuum_freeze_table_age，不改 autovacuum_freeze_max_age。实际值会被 95% 的上限截断，默认 max 为 2 亿时，你写 3 亿，生效的是 1.9 亿。看起来调高了，其实没有。

第二，把 vacuum_freeze_table_age 设成 0 并长期保留。设 0 会让每一次 VACUUM 都走激进扫描，普通维护瞬间变成全表扫描，I/O 和 WAL 都会明显上升。它只适合一次性的 VACUUM (FREEZE)，不适合作为常态配置。

第三，把它当成 autovacuum 的启动阈值。autovacuum 的常规触发看死元组和插入元组的阈值，防回卷触发看 autovacuum_freeze_max_age；vacuum_freeze_table_age 只决定“已经跑起来的 VACUUM 要不要做激进扫描”。把它设成 1 亿，不会让 autovacuum 在 1 亿时就启动。

第四，单表存储参数写错名字。ALTER TABLE 里应该写 autovacuum_freeze_table_age，不是 vacuum_freeze_table_age。写成后者会直接报参数不存在，但很多人复制粘贴时并不检查。

第五，只盯 XID，不看 multixact。vacuum_multixact_freeze_table_age 和 autovacuum_multixact_freeze_max_age 是另一条独立的安全线。大量行锁、外键、SELECT FOR UPDATE 的场景，XID 年龄很健康，MXID 却可能先到红线。

第六，忽略长事务、idle in transaction、预备事务和复制槽。它们会压住最老的事务号，VACUUM 无法冻结比它更新的行，relfrozenxid 自然推不动。参数没问题，年龄照样涨，先查 pg_stat_activity、pg_prepared_xacts 和 pg_replication_slots。

第七，把冻结当成清理膨胀。冻结只是把老行标记成不再依赖 XID，死元组的空间回收是另一回事。表膨胀严重时，该做的是 vacuum、分区、重建或 pg_repack，而不是继续调冻结参数。

第八，在业务高峰对大表执行 VACUUM (FREEZE)。完整扫描加 WAL，主库延迟、备库延迟、IOPS 会一起抖动。要放在维护窗口，配合 cost delay 或限流，并且提前评估复制带宽。

第九，以为改完配置文件就立刻生效。vacuum_freeze_table_age 可以 reload，autovacuum_freeze_max_age 只能在服务启动时设置，必须重启。改完用 pg_settings 的 source 和 pending_restart 核实，不要只看配置文件。

第十，不做监控，等告警出现才处理。事务号剩余 4000 万时系统才开始告警，真到只剩几百万时，能做的只剩停写、冻结、重启。应该提前按年龄设置阈值告警，例如单表年龄超过 5 亿、或达到 autovacuum_freeze_max_age 的 70% 就介入。

## 八、生产环境的最佳配置建议

没有一套参数能包打天下，但可以给出一组有依据的起点。

基线配置，适合大多数中小型 OLTP 实例：autovacuum 保持开启，autovacuum_max_workers 设 3 到 6，autovacuum_freeze_max_age 保持 2 亿，vacuum_freeze_table_age 保持 1.5 亿，vacuum_freeze_min_age 保持 5000 万，vacuum_failsafe_age 保持默认 16 亿，log_autovacuum_min_duration 设 10 秒，排查期可以临时降到 1 秒。这套组合等于默认值，重点是把 autovacuum 从长事务和复制槽里解放出来。

高写入、大表较多的实例：autovacuum_freeze_max_age 设 5 亿到 10 亿；vacuum_freeze_table_age 取它的 85% 到 90%，也就是 5 亿配 4.25 亿到 4.5 亿，10 亿配 8.5 亿到 9 亿；vacuum_freeze_min_age 维持 5000 万到 1 亿。这个区间能把冻结周期拉长到 3.5 亿到 8 亿事务，同时把 pg_xact 控制在 125MB 到 250MB 左右。

冷表、历史表、只插入的大表：autovacuum_freeze_max_age 可以设 10 亿到 15 亿，vacuum_freeze_table_age 取 0.9 倍左右。只插入的表，单表 autovacuum_freeze_min_age 调到 1000 万到 2000 万，让普通 autovacuum 尽早冻结。冷表则相反，重点是减少全扫次数，可以在维护窗口安排 VACUUM (FREEZE) 一次性压年龄。

分区表：先定全局的 autovacuum_freeze_max_age，再对叶子分区设置 autovacuum_freeze_table_age。热分区靠默认，冷分区抬高，只插入分区降低 freeze_min_age。父表不支持存储参数，脚本要落到具体的分区名上。

变更方式：全局参数用 ALTER SYSTEM SET 写入 postgresql.conf，vacuum_freeze_table_age 执行 SELECT pg_reload_conf() 生效；autovacuum_freeze_max_age 需要重启，必须排窗口。单表参数用 ALTER TABLE 表名 SET (autovacuum_freeze_table_age = 值)，改完查 pg_class.reloptions 确认。所有变更都要记录基线，方便回滚。

最后一步是验证：在业务低峰对大表执行 VACUUM (VERBOSE, ANALYZE)，观察 relfrozenxid 是否推进、耗时多长、WAL 增量多少、备库延迟是否可控。如果一次 aggressive scan 超过了维护窗口，说明阈值还得再调，或者表本身需要拆分、分区。参数只是结果，表设计和维护能力才是原因。

## 九、结语

vacuum_freeze_table_age 只决定“什么时候做一次彻底冻结”。真正决定回卷风险的，是 XID 消耗速度、长事务、复制槽、autovacuum 能不能跑完，以及表的大小和分区设计。把这些底子处理好，参数是最后一道保险；底子没处理好，参数调得再漂亮，也只是把问题往后推了几天。

参考资料：PostgreSQL 官方文档 Section 24.1 Routine Vacuuming、Section 19.10 Vacuuming。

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