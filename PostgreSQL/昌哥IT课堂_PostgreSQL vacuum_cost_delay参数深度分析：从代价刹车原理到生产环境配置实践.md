你好,我是昌哥,进免费技术交流群或咨询加微信: rscpass

## 写在前面：先确认这个参数还活着

动笔之前我先做了一件事——确认 `vacuum_cost_delay` 在当前 PostgreSQL 版本里是否还存在。这个动作比想象中重要，因为 PostgreSQL 这些年清理机制改得太快，很多流传甚广的调优文章里写的参数，早就在某个大版本里被删掉了，照着配只会换来一句 `unrecognized configuration parameter`。

结论是：这个参数活着，而且活得很好。它自 PostgreSQL 8.0 引入，一路存活到 PostgreSQL 18 稳定版以及 19 的开发分支，从未被标记为废弃，也没有被移除。变的只是它的类型——早年是整型，后来被改造成浮点型，为的是支持亚毫秒级的延迟设置。

但这里有个更关键的真相，也是本文的立论基础：**它的默认值是 0，而 0 意味着这个功能默认是关闭的**。绝大多数人从来没碰过它，也从来没意识到自己正因为这个"没碰过"而踩坑。

## 一、这个参数到底在管什么

PostgreSQL 的 MVCC 机制决定了 UPDATE 和 DELETE 不会真的抹掉旧行，只是把它们标记成"死元组"。VACUUM 的职责就是把这些死元组占的空间收回来，同时更新可见性映射、推进冻结年龄防止事务 ID 回卷。

问题在于，VACUUM 干活是把相关的页从头到尾读一遍，再把该改的页写回去——读一遍，写一遍，磁盘 I/O 实打实。更要命的是它不是偶尔跑一次，而是由 autovacuum 守护进程在后台常驻、按需自发地扫。如果完全放开，多个 worker 会合力把磁盘带宽吃满，此时业务查询也想读盘，却排不上队，延迟飙升——数据库被自己家的清道夫饿死。

`vacuum_cost_delay` 就是给 VACUUM 装的那副刹车。它的定义朴素到一句话能说完：**当累计代价超过 cost limit 时，进程休眠多少毫秒，然后重置计数器继续干**。

注意这里的表述——不是"停下来"，而是"扫一阵、歇一阵"。它削的是 I/O 峰值，不是取消 I/O。这正是它能让 autovacuum 常驻后台又不惹人烦的全部秘密。

## 二、必须连同理解的两个搭档

单独调 `vacuum_cost_delay` 是没有意义的，因为它是个纯时间量，真正决定"干多少活才歇"的是代价账本。这三样东西必须一起看。

账本的记法是这样的：VACUUM 每碰一页就记一笔——页面在共享缓冲区里命中，`vacuum_cost_page_hit` 记 1；没命中得从盘读，`vacuum_cost_page_miss` 记 2；这一页被它改脏了要写回，`vacuum_cost_page_dirty` 记 20。脏页的权重是命中的二十倍，因为写盘才是真正拖慢磁盘、挤占业务的元凶。

这几笔账累加进一个叫 `VacuumCostBalance` 的计数器，跟着扫描主循环一起涨。攒到 `vacuum_cost_limit`（默认 200）就触发刹车，按公式算出毫秒数去睡：

msec = vacuum_cost_delay × accumulated_balance / vacuum_cost_limit

这里藏着一个很多人不知道的细节：实际休眠时长不是固定值，而是按超额比例缩放的。因为某些持有关键锁的操作期间不允许进入延迟，代价可能远远冲过上限，此时若老老实实睡 `vacuum_cost_delay` 那么久就太荒谬了。所以非并行 VACUUM 的休眠上限是 `vacuum_cost_delay × 4`，并行 VACUUM 是 `vacuum_cost_delay × 4 × 活跃进程数`，且单次绝不超过一秒。

把默认值代进去算一笔账，答案会非常直观。以 PostgreSQL 18 为例（miss=2、dirty=20、limit=200、delay=2ms）：

最坏情况，每页都是"从盘读 + 弄脏"，单页代价 22，一个周期只能处理 9 页左右，睡 2ms，每秒大约四五千页，折算下来量级在几十 MB/s。而最好情况——页面全在缓存里且无需修改，单页代价 1，一个周期能扫 200 页，每秒十万页量级。

两种场景差了二十倍。这说明一件事：**同一套参数在不同数据温度下的实际节流强度完全不同，任何"推荐值"脱离了缓存命中率都是空谈。**

## 三、版本差异：这里坑最深

如果你手上有多个版本的集群，下面这段请务必看完，因为同一份 `postgresql.conf` 拷到不同版本上，行为差异大得超乎预期。

**PostgreSQL 12 是一道分水岭。** 在此之前，`autovacuum_vacuum_cost_delay` 的默认值是 20ms——那是为机械硬盘时代标定的。20ms 是什么概念？每秒最多 50 个周期，把 autovacuum 的磁盘读吞吐死死压在 8MB/s 左右。现代 SSD 上一块几百 GB 的表，按这个速度清理，死元组的生成速率轻松超过清理速率，表就永久性地落后了。12 版本把这个默认值砍到 2ms，等于默认加速十倍，这是社区承认"世界已经变了"。

**PostgreSQL 14 又改了一件 tacit 的事。** `vacuum_cost_page_miss` 的默认值从 10 降到 2。提交理由写得很明白：2004 年引入代价延迟时，默认值反映的是当年的硬件趋势和 PostgreSQL 自身的一些历史限制，而这二十年里两方面都有了巨大改进。降到 2 之后，脏页的"惩罚"正好是 miss 的十倍。叠加 12 版本的 delay 调整，PG14 默认配置下 autovacuum 的磁盘读吞吐上限从 PG11 的约 8MB/s 涨到约 400MB/s——五十倍差距，而这两者都是"默认配置"。

**PostgreSQL 18 改的是可观测性，这是我认为最被低估的一处改进。** 新增 `track_cost_delay_timing` 参数（默认 off），打开后 `pg_stat_progress_vacuum` 和 `pg_stat_progress_analyze` 会多出一列 `delay_time`，报告因代价延迟而休眠的累计毫秒数；VACUUM VERBOSE 的输出里、以及 `log_autovacuum_min_duration` 触发的日志行里也会带上这个数字。

为什么这条重要？因为在此之前，"autovacuum 跑在三小时没结束"这句话描述了两种完全不同的处境，而服务器不给你任何手段分辨：一种是这表真有三小时的活要干，另一种是这个表只有二十分钟的活，而 vacuum 每一秒里绝大部分时间在睡觉。后者你如果按"活多"去理解，加内存、加 worker，全是无用功——它压根不缺资源，它是被你自己的节流设置按住了。

还有个顺带的坑：这个参数是服务端发了信号才采集的，你在自己会话里 `SET` 它毫无意义——你关心的是 autovacuum worker，那是由服务器拉起的进程。必须 `ALTER SYSTEM SET ... = on; SELECT pg_reload_conf();` 让它全局生效，且 reload 即可，不用重启。另外官方文档也提示了默认关闭的原因：反复查询系统时钟在某些平台上开销不小，建议先用 `pg_test_timing` 量一下本平台的计时开销。

## 四、五种典型的坑

**坑一：把 delay 当唯一的旋钮。** 这是最普遍的误用。delay 只决定"歇多久"，不决定"歇多勤"。真正决定吞吐量级的是 limit 和三个 page cost。文档原话是：调 VACUUM 资源消耗，最好通过改其他代价参数来实现，delay 应该保持在你的平台能稳定测量的最小值。把 delay 从 2ms 调到 20ms 想让它快点，方向就是反的。

**坑二：无脑照搬 10 毫秒。** 早年文档确实提过"许多系统上休眠延迟的有效分辨率是 10 毫秒，设成非 10 倍数可能等同于向上取整"，于是网上流传着"必须设 10 的倍数"的说法。这段描述在新版文档里已经被删掉了，取而代之的是"亚毫秒值在老平台上可能测不准，但请把 delay 保持在你平台能稳定测量的最小值，大的延迟没有好处"。在现代 Linux 上 1ms、甚至 0.5ms 都是可控的。照着 10ms 配，等于凭空把清理速度压掉一个数量级。

**坑三：加了 worker 却没加预算。** 这条坑死的人最多。`autovacuum_vacuum_cost_limit` 默认 -1，意思是继承 `vacuum_cost_limit` 的 200，而且**这个总额度是所有活跃 worker 共享的**——源码里 `do_autovacuum` 会把总预算按当前活跃 worker 数摊薄，每个 worker 只拿到一份。三个 worker 时每人约 67，加到五个每人只剩 40。所以"清理太慢，我把 autovacuum_max_workers 从 3 调到 6"这个操作，在不动 limit 的前提下，会让每个 worker 更慢。加 worker 必须同比加 limit，否则是负优化。

**坑四：全局放行。** 把 `autovacuum_vacuum_cost_delay = 0` 写在全局配置里，等于对所有库所有表解除节流。0 这个值的语义是"完全禁用基于代价的延迟"，worker 会全速跑到磁盘的极限。除非你的存储 I/O 确实充裕到能同时吃下业务峰值和清理峰值，否则这不是调优，是把风险从"表膨胀"挪到了"业务抖动"。真要放行，用表级覆盖精准打在那一两张热点表上。

**坑五：调完参数发现没用，因为根本不是节流的问题。** 这是最浪费时间的一种。如果有一个长事务、`idle in transaction` 的会话，或者一个失效的复制槽，钉住了 oldest xmin 视界，那么无论你把 limit 调到多高、delay 调到多低，比那个快照更新的死元组一个都删不掉，而监控曲线长得和"节流太紧"一模一样。同样地，触发阈值没调的话，一张十亿行的表按默认 `scale_factor=0.05` 要攒到五千万死元组才触发清理——这时候你去动 cost 参数是纯粹的隔靴搔痒。

**正确的排查顺序永远是**：先查 `pg_stat_activity` 里 `backend_xmin` 最老的那几个会话、查 `pg_replication_slots` 里的 inactive slot，确认视界没被钉住；再看 `pg_stat_user_tables` 的死元组比例和 `last_autovacuum` 间隔，判断是"触发太晚"还是"跑得太慢"；只有确认是后者，才轮到动 cost 参数。

## 五、生产环境配置建议

先给一个判断基准，再给分档配置。

判断"autovacuum 是不是正在输"有两个信号：死元组比例持续爬过 15% 到 20%；以及一张明显还在写入的表，`last_autovacuum` 与当前时间的差距越拉越大。有一条一定要记住——`pg_stat_user_tables.n_dead_tup` 是估算值，由统计采集更新，读到 0 不代表没有死元组，只代表最近没更新过这个计数器。

**小型实例、低写入、机械盘或云盘基础型。** 保持默认即可，不要动。`autovacuum_vacuum_cost_delay = 2ms`（PG12+ 默认）、`autovacuum_vacuum_cost_limit = -1`（继承 200）。这套配置是 PostgreSQL 的保守哲学，优先保证业务稳定，代价是清理慢，但小写入量下慢也够用。

**中型实例、SSD、中等写入，已出现轻微膨胀迹象。** 这是最常见的生产档位：

```
autovacuum_vacuum_cost_delay = 1ms
autovacuum_vacuum_cost_limit = 1000
autovacuum_max_workers = 4
```

delay 砍半、limit 提到 1000，通常能让清理吞吐提升数倍，同时业务侧基本无感。

**大型实例、NVMe、高并发高写入、大表多、膨胀是长期困扰。**

```
autovacuum_vacuum_cost_delay = 1ms
autovacuum_vacuum_cost_limit = 2000 到 5000
autovacuum_max_workers = 4 到 5
maintenance_work_mem = 1GB
```

注意 limit 已经相当高，务必配合磁盘 I/O 监控一起上，确认 `%util` 和读写延迟没有被打满。`maintenance_work_mem` 要跟着加，否则 worker 装不下死元组 ID，会反复多轮扫索引，你加的 I/O 预算全浪费在重复扫描上。

**超大并发写入、I/O 能力确实充裕。** 可以考虑 `autovacuum_vacuum_cost_delay = 0` 彻底放行，但前提写清楚：存储 I/O 能力强，且能容忍清理与业务争抢。这是"宁可业务受点影响也要保住清理速度"的取舍，通常在写入峰值期临时开，或者用表级覆盖精准使用，**不建议作为全局长期配置**。

**PG18 及以上，把可观测性打开。** 这是我最推荐的一条，成本极低：

```
ALTER SYSTEM SET track_cost_delay_timing = on;
ALTER SYSTEM SET log_autovacuum_min_duration = '1s';
SELECT pg_reload_conf();
```

然后隔几秒采两次 `pg_stat_progress_vacuum`，用 `delay_time` 的增量除以墙钟时间的增量。如果那个比例超过 0.9，说明这个 worker 九成时间在睡觉——你现在有证据了，可以放心大胆地去放 limit，而不是猜。

**表级覆盖永远优先于全局调整。** 真正需要激进清理的从来不是整个库，而是那几张写入最凶的表。先把写入量前十到二十张表捞出来，对它们单独下手：

```
ALTER TABLE orders SET (
  autovacuum_vacuum_cost_delay = 0,
  autovacuum_vacuum_cost_limit = 10000,
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_vacuum_threshold = 1000
);
```

改出问题想回退：`ALTER TABLE orders RESET (autovacuum_vacuum_cost_delay, autovacuum_vacuum_cost_limit);`。表级覆盖的杀伤面只在一张表内，试错成本远低于全局改动——这是它能让你睡得着的原因。

最后三句提醒，都是拿事故换来的。

第一，limit 和 delay 都是 SIGHUP 上下文，`pg_reload_conf()` 即可生效，不用重启；但 `autovacuum_max_workers` 在 PG17 及以前需要重启，PG18 起拆成了 `autovacuum_worker_slots`（需重启）和 `autovacuum_max_workers`（可在线调），扩容前先确认版本。

第二，调优不是一锤子买卖。写入模式会变，表会长大，今天对的 scale_factor 到五千万行时就是错的。每次改动后一周复查一次死元组比例，迭代着调，不要猜一次就走。

第三，也是最要紧的一条：任何时候都不要在生产表上 `autovacuum = off` 来缓解 I/O 压力。那是通往事务 ID 回卷和强制停库的直达路径，代价是整库不可用，比抖动严重若干个数量级。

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
