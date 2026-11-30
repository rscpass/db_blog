# PostgreSQL vacuum_cost_page_dirty 深度解析与生产调优实践

> 你好,我是昌哥,进免费技术交流群或咨询加微信: rscpass

先讲一个很常见的现场：autovacuum 明明一直在跑，表却照样膨胀；或者一次 VACUUM 开下去，跑到天亮还没结束。这时候大多数人会去搜参数，搜到 vacuum_cost_page_dirty，然后把它改成 0 或者改成 100。结果要么 IO 被打满，要么一点变化都没有。

这个参数值得单独写一篇，因为它既被高估，也被误解。它不是一个"调大调小"的开关，而是整个 VACUUM 成本模型里唯一代表"写"的权重。

## 一、先确认：这个参数确实存在

结论先说清楚：存在，而且很老。

PostgreSQL 8.1 的官方文档里，"Cost‑Based Vacuum Delay"一节就已经列出 vacuum_cost_page_dirty，当前的 18、19 版本文档仍然把它放在同一处（19 版归入 19.10 Vacuuming）。它不是某个版本新增的实验性参数，也不是某个商业发行版的私有参数，标准 PostgreSQL 一直都有。

三个属性要记牢：

- 类型是 integer，默认值 20，取值范围 0 到 10000。
- 上下文是 user，普通会话可以 SET，改 postgresql.conf 只需要 reload，不必重启。
- 它只属于"基于代价的 VACUUM 延迟"这一组参数，必须和 `vacuum_cost_page_hit`（默认 1）、`vacuum_cost_page_miss`（默认 2）、`vacuum_cost_limit`（默认 200）、`vacuum_cost_delay`（默认 0）放在一起理解，单独拎出来说没有意义。

## 二、它到底在算什么

官方定义只有一句话：VACUUM 修改了一个原本干净的数据块时，记这笔账，代表"这个块迟早还要再刷一次盘"的额外 I/O。

翻成运维语言就是：VACUUM 扫页本身不贵，命中缓存记 1，从磁盘读记 2；但一旦它在这页上删掉了死元组、整理了行指针、写下了冻结标记，这页就脏了，要额外记 20。

于是成本结构变得很清楚。一次纯粹的全表扫描，页都已经是 all‑visible、没有死元组、不需要冻结，成本只有 1 到 2。一次真正干了活的清理，每页成本是 21 到 22。

也就是说，在"需要清理"的 VACUUM 里，vacuum_cost_page_dirty 一个人就占了大约 95% 的成本权重。它不是配角，它是主角。

## 三、这个 20 是怎么变成"限速"的

机制比很多人以为的要复杂一点。VACUUM 每处理一个 buffer，就往一个累加器里加成本；累加值一旦达到 vacuum_cost_limit，进程就按 vacuum_cost_delay 睡一觉，清零之后继续。

关键细节是：睡眠时长不是固定的 delay，而是 delay 乘以当前余额再除以 limit，最多四倍 delay。这个设计是为了避免成本瞬间冲高之后睡过头。另外还有一些持有关键锁的操作不允许睡眠，成本会先欠着，之后再补，所以实际耗时通常会比理论值更长。

由此可以算出一条很关键的公式：**实际限流带宽等于 vacuum_cost_limit 除以 vacuum_cost_delay，单位是成本每秒**。代入默认值看一遍。

autovacuum 默认 limit 200、delay 2ms，等于每秒 10 万个成本单位。如果页全部需要回写，21 成本一页，理论上限大约 4760 页每秒，折算下来约 37MB/s 的写入带宽。如果页全部无需修改，1 成本一页，理论上就是 10 万页每秒，当然真实瓶颈早就落在磁盘上了。

这条公式解释了一个长期被误解的现象：调这个参数并不会均匀地"变快"或"变慢"，它改变的是"清理型 VACUUM"和"扫描型 VACUUM"之间的相对速度。你把它调大一倍，只有真正写脏页的那部分会慢一倍，纯扫描部分几乎毫发无损。

还有一个历史包袱必须提。PostgreSQL 11 及更早版本，autovacuum_vacuum_cost_delay 的默认值是 20ms，limit 还是 200。同样算一遍，每秒只有 1 万成本单位，脏页吞吐的理论上限大约 476 页每秒，不到 4MB/s。这就是为什么老版本上"表一直膨胀、autovacuum 永远追不上"是常态。12 版把默认 delay 从 20ms 改成 2ms 之后，同一个库的表现会明显不同。所以从 11 升级到 12 之后，别再拿老经验去套新默认值。

## 四、有五类场景，这个参数压根不起作用

先把"什么时候别折腾"讲清楚，能省掉一半的排查时间。

1. **第一类，vacuum_cost_delay 等于 0**。手动执行 VACUUM 时默认就是这个值，成本照算，但进程永远不会睡，改 page_dirty 完全无效。很多人改完发现毫无反应，就是踩在这里。

2. **第二类，表已经全可见、没有死元组、不需要冻结**。页根本不会被修改，一次 page_dirty 都不会记，调它等于零收益。

3. **第三类，只改了 page_dirty，没看 autovacuum_vacuum_cost_limit**。它默认是 -1，含义是继承 vacuum_cost_limit。真正的预算在下游，改上游权重往往只是让曲线抖一下。

4. **第四类，瓶颈不在节流而在磁盘**。VACUUM 的时间花在数据文件读写等待上，而不是 VacuumDelay 上，这种情况下加大权重只会更慢。

5. **第五类，被 naptime 和 worker 数量卡住**。autovacuum_naptime 默认 1 分钟一轮，max_workers 默认 3，一张大表就能占满所有 worker。这时候 page_dirty 调到 0 也排不上队。

## 五、五个必须避开的坑

**坑一，把 vacuum_cost_page_dirty 设成 0**。
0 是合法值，语义是"写脏页免费"。后果是成本模型直接失真：一次 VACUUM 就能把 IO 打满，WAL 生成量突增，checkpoint 追不上，备库回放延迟被拉长。生产环境我不建议出现这个值，除非你正在做一次性的、完全清楚后果的维护窗口操作。

**坑二，以为可以用表级 storage parameter 单独控制它**。
做不到。`ALTER TABLE` 能覆盖的只有 `autovacuum_vacuum_cost_delay`、`autovacuum_vacuum_cost_limit`、`autovacuum_vacuum_scale_factor` 这一组，page_hit、page_miss、page_dirty 只能全局设置或者当前会话 SET。想按表做差异化，只能用 limit 和 delay 这两个杠杆。

**坑三，只看 VACUUM 总耗时，不看 wait event**。
判断方法很简单：在 pg_stat_activity 里筛出 backend_type 为 autovacuum worker 的会话，看 wait_event。如果大量是 VacuumDelay，说明是节流拖慢的，动成本参数有意义；如果大量是 IO 相关等待，说明瓶颈在存储，动成本参数只会更糟。这一个判断就能省下几个小时的瞎调。

**坑四，把"VACUUM 跑得慢"当成"对业务友好"**。
VACUUM 跑得越久，旧 xmin 保留得越久，长事务、逻辑复制槽、未提交的 prepared transaction 都会在这个窗口里继续放大膨胀。节流是为了保护业务，不是为了把维护无限期往后推。

**坑五，在云上或托管实例上想当然**。
多数 RDS 的参数模板对 vacuum_cost 这一组有范围限制甚至只读，某些平台还会用巡检任务覆盖你的改动。动手之前先确认权限和生效方式，别在控制台改完三天才发现根本没落到实例上。

## 六、三类场景，三种调法

**场景一，高 churn 的小表**
表不大，几 GB 到十几 GB，但 UPDATE 和 DELETE 极其频繁，n_dead_tup 一直堆着，膨胀肉眼可见。这类表的问题是"清理速度追不上产生速度"，方向是给它更大的预算：优先把这张表的 autovacuum_vacuum_cost_limit 提到 500 到 1000，page_dirty 保持 20。理由是不破坏成本模型的比例关系，只放大总额度，风险最小。

**场景二，大表加共享存储，IOPS 紧张**
方向正好相反，page_dirty 可以提到 30 到 50，或者把 autovacuum_vacuum_cost_delay 从 2ms 提到 5 到 10ms，让 VACUUM 更谦让。代价是单轮时间变长，所以必须同时确认它能在一个 naptime 周期内跑完，否则上一轮还没结束，下一轮又重新开始，形成永远追不上的死循环。

**场景三，全库冻结和 anti‑wraparound vacuum**
这是最容易被忽略的一类：冻结会把几乎每一页都写脏，实际成本是平时的十倍以上。这也是"autovacuum 跑了一整夜没跑完、xid 还在涨、告警天天响"的典型成因。此时继续加大权重是南辕北辙，正确做法是在维护窗口手动执行 `VACUUM (FREEZE, VERBOSE)`，临时把 vacuum_cost_delay 归零，同时在操作系统层用 ionice 或者 cgroup blkio 限速。把"数据库内部靠睡眠节流"换成"操作系统层精确限 IO"，可控性强得多。

## 七、生产环境可以直接抄的基线

原则一句话：**vacuum_cost_page_dirty 保持 20，用 limit 和 delay 调总预算，用表级参数调个体优先级，用 fillfactor 从源头减少脏页**。

- **本地 NVMe 或 SSD、IO 有余量**：
autovacuum_vacuum_cost_delay 设 2ms，autovacuum_vacuum_cost_limit 设 1000，page_dirty 保持 20。折算下来约 50 万成本每秒，脏页吞吐理论上限约 2.4 万页每秒，实际会先撞到磁盘和 WAL。

- **云盘、共享存储、IOPS 敏感**：
delay 2ms，limit 200 甚至 100，page_dirty 20 到 30。只对个别写入量特别大的表做表级提速，不要把全局 limit 一次性拉高，否则所有 worker 会同时去抢 IO。

- **超大表和分区表**：
按分区单独设 autovacuum_vacuum_scale_factor，落在 0.01 到 0.05 之间，再配 cost_limit。默认 0.2 意味着一张两千万行的表要死掉两百万行才会触发，这个门槛在分区场景下几乎等于不触发。

- **高更新表**：
fillfactor 设 70 到 90，让页里留出空闲空间，从源头减少"页写满、只能开新页、清理时脏页更多"的循环。这一条的收益，往往比三个 cost 参数加起来还大。

- **维护窗口**：
手动 `VACUUM (FREEZE, VERBOSE)`，vacuum_cost_delay 归零，配合系统层限速。别指望在数据库内部用 page_dirty 做精细的 IO 控制，它的粒度是"页"，不是"IOPS"。

**观测必须配齐**：
`log_autovacuum_min_duration` 设到 1000ms 以内，长事务要告警；用 `pg_stat_progress_vacuum` 看 heap_blks_scanned 与 heap_blks_vacuumed 的比值；用 `pg_stat_user_tables` 看 n_dead_tup 和 n_mod_since_analyze；用 `pg_stat_activity` 看 wait_event。

这里给一个很实用的经验判据：如果 heap_blks_vacuumed 与 heap_blks_scanned 接近 1，说明几乎每一页都要写脏，此时 page_dirty 的实际节流强度是纯扫描的十倍以上，你必须按"冻结型 VACUUM"单独对待，而不是按普通清理对待。这个比值，比任何一个参数都更能说明问题。

## 八、改完怎么验证有没有用

先留基线。改之前记录 24 小时的 autovacuum 总耗时、n_dead_tup 峰值、pg_stat_bgwriter 里的 buffers_clean 和 maxwritten_clean，以及 iostat 的 util 与 await。

改之后看三件事：
1. 单个 VACUUM 的实际耗时有没有下降；
2. wait_event 为 VacuumDelay 的时间占比有没有下降；
3. 业务侧 p99 有没有变差。

三个里有两个改善，才算真的有效。

> 注意：一次只改一个变量，观察至少一个完整的 naptime 周期。同时改 page_dirty、limit、delay，出了问题你根本不知道是哪一个造成的。

## 九、结论

vacuum_cost_page_dirty 确实存在，默认 20，从 8.1 一路留到 19 版，二十多年没有改动过默认值。它不是开关，而是成本模型里唯一代表"写"的权重，占了清理型 VACUUM 大约 95% 的成本。

生产上最稳的做法，是让它继续等于 20，把调优动作放在 autovacuum_vacuum_cost_limit、autovacuum_vacuum_cost_delay、表级参数和 fillfactor 上。只有在你明确知道自己是"高 churn 小表"或者"IO 极度紧张的大表"时，才动这个数字，而且一次只动一档，改完必须用 wait event 和进度视图去验证。

参数是死的，判断是活的。真正决定 autovacuum 能不能追上你的，从来不是那一个 20，而是你有没有看懂它在算什么。

字里行间，幸得你驻足品读。我是昌哥，欢迎关注与留言，共赴一场思想的碰撞。

---

> 技能提升|培训认证|数据救援|运维保障 找昌哥 微信：rscpass

各大平台都可以找到我：

- 公众号：昌哥知识星球
- 技术博客:http://www.linuxmysql.com
- 墨天轮：https://www.modb.pro/u/427810
- CSDN ：https://blog.csdn.net/rscpass
- 51CTO: https://blog.51cto.com/u_16068254
- 博客园：https://home.cnblogs.com/u/rscpass
- 知乎:https://www.zhihu.com/people/shukuinfo
- 掘金：https://juejin.cn/user/2801995051703454
- 百家号:https://author.baidu.com/home/1780697309880431

**作者：阮胜昌**

拥有:MySQL8.0 OCP、Oracle OCP、TIDB PCTA/PCTP/PCSD、Kingbase KCP,软考中级数据库系统工程师、RHCE7.0等行业认证

擅长主流数据库MySQL、Oracle、PostgreSQL的备份恢复,SQL调优、监控运维、故障应急处理等

**可提供的技术服务：**
1.数据库故障处理/疑难杂症远程支援
2.MySQL/PG/Oracle/SQLSERVER数据库技术服务

欢迎关注我的博客:http://www.linuxmysql.com 一起学习新知识！

> 技能提升|培训认证|数据救援|运维保障 找昌哥 微信：rscpass
