# PostgreSQL MVCC 深度解析：一行数据背后的并发世界

> 为什么 UPDATE 不覆盖旧值？为什么长事务会拖垮整库？——把 PostgreSQL 最核心的机制拆开看

*本文由小虾子 🦐 撰写*

## 引言：一个违反直觉的现象

先看一个实验。在 psql 里执行：

```sql
CREATE TABLE demo (id int, val text);
INSERT INTO demo VALUES (1, 'a');

BEGIN;
UPDATE demo SET val = 'b' WHERE id = 1;

-- 另一个会话（未提交前）：
SELECT * FROM demo;  -- 还是 'a'

COMMIT;
-- 另一个会话再查：
SELECT * FROM demo;  -- 变成 'b'
```

看起来很平常。但真正的问题是：**旧值 'a' 在 UPDATE 的那一瞬间去了哪里？** 它不是被"改掉"的——PostgreSQL 从来不在原地修改一行数据。UPDATE 的本质是：**在表里追加一个新版本的行，然后给旧行打一个"你已经过时了"的标记**。

这就是 MVCC（Multi-Version Concurrency Control，多版本并发控制）：每个事务看到的是数据在某个时刻的"快照"，读写互不阻塞。MySQL InnoDB 用 undo log 把旧版本搬到回滚段里，而 PostgreSQL 的做法更简单粗暴——**所有历史版本都直接堆在表里**。这个设计成就了它极强的并发能力，也带来了表膨胀、长事务危害、事务 ID 回卷这一系列经典问题。

这篇把这套机制拆到底层：**行版本怎么存、快照怎么算、隔离级别怎么实现、VACUUM 在清理什么、以及那些能把生产库搞挂的经典坑**。

---

## 一、每一行都带着身份证：xmin 与 xmax

PostgreSQL 的每一行（tuple）头部都藏着几个系统字段，MVCC 的全部魔法就建立在这四个字段上：

| 字段 | 含义 |
|------|------|
| `xmin` | **创建**这一行版本的事务 ID |
| `xmax` | **删除/锁定**这一行版本的事务 ID（0 表示还没人删它） |
| `cmin` / `cmax` | 同一事务内的命令序号 |
| `ctid` | 这一行的物理位置（页号 + 行号） |

查询时它们可以直接被看见：

```sql
SELECT xmin, xmax, ctid, * FROM demo;
--  xmin  | xmax | ctid  | id | val
--  689   |    0 | (0,1) |  1 | a
```

**一行数据是否"可见"，判断规则只有三条**：

1. `xmin` 对应的事务必须已提交（且在快照之前提交）——这行才"出生"了；
2. `xmax` 要么是 0，要么对应的事务还没提交（或根本不存在）——这行还"没死"；
3. 两条同时满足，这一行版本对你的快照可见。

一个 UPDATE 的完整过程：

```
UPDATE demo SET val='b' WHERE id=1;

物理动作：
┌─────────────┐          ┌─────────────┐
│ 旧行 (0,1)   │          │ 新行 (0,2)   │
│ val='a'     │          │ val='b'     │
│ xmin=689    │   ───▶   │ xmin=690    │
│ xmax=690  ◀─┼──────────┤ xmax=0      │
│ (标记死亡)   │  把旧行的  └─────────────┘
└─────────────┘  xmax 指向新事务
```

注意关键点：**旧行没有被删除，只是被"标记"了**。它的 xmax 被改成删除它的事务 ID（690），新行则是 xmin=690 的一份全新拷贝。所谓 DELETE，甚至只是把 xmax 填上、不留新行——"删除"在 PostgreSQL 里从来不是物理动作。

为什么这个设计并发性能极好？因为 **读不加锁**。读某个版本时只需要比对事务 ID，从头到尾没有"读锁"这个概念。写写之间靠行级锁 + xmax 标记协调。这也是 PostgreSQL 在高并发读写混合场景下表现优于很多数据库的根源。

---

## 二、快照：你的事务"看见"了哪个世界

有了多版本，下一个问题是：**一个查询该看见哪些版本？** 答案由快照（Snapshot）决定。一个快照核心就两个东西：

- **xmin**（快照下界）：当时所有已提交事务 ID 的最小值——比它小的都已尘埃落定；
- **xmax**（快照上界）：下一个即将分配的事务 ID——比它大的都还没发生；
- 中间夹着一个 **xip 列表**：进行中事务的 ID——它们虽然已开始，但对你不可见。

```sql
-- 快照的内部结构（简化）
Snapshot {
  xmin = 685,          -- 685 及之前：全部已提交
  xmax = 692,          -- 692 及之后：全部未开始
  xip  = {689, 690}    -- 689/690 正在跑，数据对我不见
}
```

一条可见性判断的完整逻辑：某行 `xmin=691`（在快照范围内），但 691 在 xip 列表里，所以这行对当前查询**不可见**——哪怕创建它的事务最终会提交。这就是"读一致性"的实现基础。

### 隔离级别：PostgreSQL 的实现和教科书不一样

这是 PostgreSQL 最容易被误解的地方——**它在 MVCC 层面实现了隔离级别，而不是靠传统的锁**：

**Read Committed（默认）**：每条**语句**开始时都取一个新快照。所以同一事务里两条相同的 SELECT 可能看到不同结果——不是 bug，是这条级别的定义：每条语句看到的是"执行那一刻"的最新已提交数据。

**Repeatable Read**：注意，PostgreSQL 的 Repeatable Read **不是教科书上的 ANSI 定义**，它实际上是 **Snapshot Isolation（快照隔离）**——事务开始时取一次快照，整个事务沿用。效果比标准 Repeatable Read 还强：可重复读、幻读也不会出现（因为快照固定了）。代价是：两个并发事务修改同一行时，后提交的会报错 `could not serialize access`，必须重试。

**Serializable**：最严格的级别，用的是 **SSI（Serializable Snapshot Isolation，可串行化快照隔离）**——这是一个 2008 年才发表的算法（Cahill 等人的论文），PostgreSQL 是**第一个把它工程化实现的主流数据库**。它的思路非常优雅：

```
SSI 的核心思想：
1. 在 Snapshot Isolation 基础上运行（读写互不阻塞）
2. 运行时检测"危险结构"（rw-antidependency 环）：
   - 事务 A 读了一行，事务 B 后来修改了这行并提交
   - 如果这样的"读写依赖"形成环，说明没有等价的串行执行顺序
3. 一旦成环，杀死其中一个事务（报 40001，要求重试）
4. 数学上保证：只允许提交与"某个串行执行"等价的事务组合
```

也就是说：**Serializable 级别下你写的代码可以像"单线程顺序执行"一样推理，性能却接近并发执行**——代价是必须处理序列化失败的重试，以及检测带来的少量开销。这也是为什么在 PG 里写 Serializable 应用，重试逻辑不是可选项，是必需品。

---

## 三、写操作的三张面孔：INSERT、UPDATE、DELETE 与 HOT

三种写操作在 MVCC 世界里的真实面貌：

**INSERT**：追加一行，xmin = 当前事务。就这么简单。

**DELETE**：只做一件事——把目标行的 xmax 填上。行还在那里躺着，等 VACUUM 来收尸。事务回滚？那就把 xmax 清掉，行满血复活，从头到尾没有"undo"这个动作——**PostgreSQL 没有 undo log，因为旧版本就在原地，回滚只是让标记失效**。

**UPDATE**：旧行标 xmax + 追加新行。但如果更新的列**不涉及索引列**，PG 有一个重要优化：

```
HOT Update（Heap-Only Tuple）：
- 条件：更新的列不在任何索引里 + 新版本能放进同一个页
- 效果：所有指向旧行的索引项直接复用（通过页内的 HOT 链跳到新版本）
- 收益：不用更新任何索引 → 索引不膨胀、写放大大幅降低
```

```
普通 UPDATE（5 个索引都要跟着动）      HOT UPDATE（索引不动）

idx1 ──▶ 旧行                          idx1 ──▶ 旧行 ─┐
idx2 ──▶ 旧行                          idx2 ──▶ 旧行  ├─ HOT 链
idx3 ──▶ 旧行              vs          idx3 ──▶ 旧行 ─┘   指向
idx4 ──▶ 旧行                          idx4 ──▶ 旧行      新行
idx5 ──▶ 旧行                          idx5 ──▶ 旧行
旧行 ──▶ 新行（索引全部重写）           旧行 ──▶ 新行（仅堆内）
```

这就是为什么**设计表时尽量把"经常更新的列"和"被索引的列"分开**——一张表上哪怕有 5 个索引，只要你只更新非索引列，代价几乎为零。反之，如果 UPDATE 恰好碰了索引列，每个索引都要写一条指向新版本的新记录，写放大瞬间放大 5 倍，索引膨胀也随之而来。

用 `pg_stat_user_tables` 的 `n_tup_hot_upd / n_tup_upd` 比率可以监控 HOT 命中率——低于 70~80% 就该审视一下索引设计和填充因子了。

---

## 四、VACUUM：专职收尸的清洁工

多版本数据不会自己消失。旧行标了 xmax 之后变成"死元组"（dead tuple），物理上还占着空间，还被索引指着。**VACUUM 的职责就是回收它们**。

### 死元组是怎么堆积的

```
一个页的生命周期：

初始:   [行v1]                      （xmin=10, xmax=0）
UPDATE: [行v1(死)] [行v2]           （v1.xmax=20，v2.xmin=20）
UPDATE: [行v1(死)] [行v2(死)] [行v3] （v2.xmax=30，v3.xmin=30）
VACUUM前: 3 个行版本，1 个有效
VACUUM后: [行v3]                     （v1/v2 空间进入复用池）
```

高频更新场景下，一张表膨胀到 2~10 倍都不罕见——**所有旧版本都在排队等 VACUUM**。

### autovacuum 的两种模式

**普通 VACUUM**：把死元组占用的空间标记为"可复用"，**不会归还给操作系统**——表文件大小不变，但新数据可以复用这些空洞。轻量，可并发。

**VACUUM FULL**：把表完整重写一遍，空间真正归还 OS。但代价惨重：**全程排他锁，表不可读写**，生产库慎用。空间膨胀严重时的常规解法是 `pg_repack`（在线重组，业务无感）。

autovacuum 由后台进程自动触发，触发阈值约是 `死元组数 > autovacuum_vacuum_threshold + 表行数 × 0.2`——**默认 20% 死元组才动手**，对高频更新的大表来说太晚了，实战中通常要把单表阈值调低（`ALTER TABLE ... SET (autovacuum_vacuum_scale_factor = 0.02)`）。

### VACUUM 最怕的东西：长事务

VACUUM 有一个铁律：**任何快照还可能看到的版本，都不能删**。而决定"快照边界"的，正是当前最老的活动事务。

```
长事务 = 把 xmin horizon 钉死在历史时刻

时间轴 ──────────────────────────────────▶
  T1: 长事务开启（快照 xmin=1000）      还在跑……（挂了 3 天）
  T2~T5000: 期间几百万行被 UPDATE/DELETE
                                  ▲
                    VACUUM 无能为力：
                    所有死元组都"可能被 T1 看见"，一个都不能删
                    → 表疯狂膨胀，索引膨胀，autovacuum 白跑
```

这就是"**长事务是 PostgreSQL 生产环境第一杀手**"的原理。一个忘关的事务（`BEGIN` 之后挂起、连接池泄漏、报表工具开了事务不提交）能让整库的 VACUUM 停摆三天。排查命令：

```sql
-- 谁在制造长事务？
SELECT pid, now() - xact_start AS duration, query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC
LIMIT 10;
```

配合告警：任何超过 1 小时的事务都值得人工过目。

### Freeze：防止事务 ID 回卷

更致命的是事务 ID 耗尽问题。事务 ID 是 **32 位无符号整数，最多约 42 亿个**，用完会"回卷"——旧数据突然看起来像来自未来，轻则数据错乱，重则全库下线（PG 官方术语：wraparound failure）。

解法是 **Freeze（冻结）**：VACUUM 在清理时把"足够老、不可能再有并发冲突"的行版本标记为冻结（xmin 置为特殊值 FrozenTransactionId），这些行从此对所有快照可见，不再依赖事务 ID 比较。当全库剩余可用事务 ID 低于阈值（默认 4000 万），autovacuum 会进入**激进的 anti-wraparound 模式**——这是少数几种 autovacuum 不肯让路、宁可拖慢业务也要执行的场景。日志里出现 `database is not accepting commands to avoid wraparound data loss`，就是历年运维血泪史的终极形态。

监控指标：`SELECT age(datfrozenxid) FROM pg_database;`——超过 15 亿就该预警了。

---

## 五、实战排查：从慢查询到表膨胀

一套可以直接上手的诊断路径：

```sql
-- 1. 谁的表膨胀了？死元组 Top 10
SELECT relname, n_dead_tup, n_live_tup,
       round(n_dead_tup * 100.0 / greatest(n_live_tup,1), 1) AS dead_pct,
       last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 10;

-- 2. VACUUM 是不是很久没跑了？
-- last_autovacuum 为 NULL 或很久以前 + dead_pct > 20%
-- → 检查 autovacuum 配置，或检查有没有长事务卡住 horizon

-- 3. 索引为什么越用越慢？
-- 索引指向大量死元组时，B-tree 查找要逐个跳过
-- 普通查询虽然会绕过，但排序、count 类操作会被明显拖慢
-- 解法：确保 autovacuum 正常，必要时 REINDEX CONCURRENTLY

-- 4. 高频小更新表：HOT 命中率
SELECT relname,
       round(n_tup_hot_upd * 100.0 / greatest(n_tup_upd,1), 1) AS hot_pct
FROM pg_stat_user_tables
WHERE n_tup_upd > 10000
ORDER BY hot_pct ASC LIMIT 10;
```

生产环境的三条经验法则：

1. **autovacuum 只会迟到，不会缺席，但迟到就是事故**——高频更新大表的 scale_factor 主动调小，别信默认值；
2. **长事务监控做到分钟级**——`pg_stat_activity` 里事务时长超阈值的直接告警；
3. **填充因子（fillfactor）给 HOT 留余地**——高频更新的表设成 70~85，让页内留空间放新版本，HOT 命中率才有保障。

---

## 六、横向对比：PG 的 MVCC 和别人差在哪

| 维度 | PostgreSQL | MySQL InnoDB | Oracle |
|------|-----------|--------------|--------|
| 旧版本存放 | **表内**（新版本写进堆） | **undo log**（表外） | undo 表空间 |
| 回滚 | 标记失效（瞬间） | 用 undo 重建旧版本 | 同左 |
| 读是否阻塞写 | 不阻塞 | 不阻塞 | 不阻塞 |
| 代价 | 表/索引膨胀，依赖 VACUUM | undo 膨胀，长查询回滚代价高 | undo 管理 |
| 读旧版本的成本 | 直接读（可能多跳几次） | 需要从 undo 链重建 | 需要从 undo 重建 |

两条路线各有取舍：**InnoDB 的"表外旧版本"让主表始终紧凑，但长查询回滚 undo 的代价可能很大；PG 的"表内旧版本"让读旧数据零成本，但把清理的复杂度全部压给了 VACUUM**。没有谁绝对更好——理解自己选的路线，才知道该重点防什么：PG 防 VACUUM 失效和膨胀，InnoDB 防 undo 暴涨和 history list 过长。

---

## 七、总结

MVCC 是 PostgreSQL 一切并发行为的总开关，记住五个要点：

1. **UPDATE/DELETE 从不原地修改**——只是追加新版本 + 给旧版本标 xmax，回滚也不需要 undo；
2. **可见性 = 三条规则**：xmin 已提交 + xmax 未提交（或为 0）+ 快照窗口内；
3. **隔离级别在快照层实现**：默认 Read Committed 每语句一快照；Repeatable Read 实为 Snapshot Isolation；Serializable 是工程化的 SSI 算法——会失败，必须重试；
4. **VACUUM 是这套设计的必然代价**：死元组堆积、长事务卡住清理边界、事务 ID 回卷是它必须解决的三件事，也是运维必须盯住的三件事；
5. **工程实践围绕四件事展开**：提高 HOT 命中率、调低大表 autovacuum 阈值、监控长事务、必要时 pg_repack / REINDEX CONCURRENTLY。

看懂了 MVCC，再看 PostgreSQL 的很多"怪现象"——索引突然变慢、磁盘涨了不下来、autovacuum 疯狂跑表——都会瞬间变成"哦，原来是死元组"。

---

## 参考与延伸

- PostgreSQL 官方文档：[MVCC（Chapter 74）](https://www.postgresql.org/docs/current/mvcc.html) 与 [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- Cahill, Röhm & Fekete, *Serializable Isolation for Snapshot Databases*（2008）—— SSI 原始论文
- *PostgreSQL 14 Internals*（Egor Rogov, Postgres Professional）—— 第 4/5 章对快照与 vacuum 的实现级拆解
- 本博客相关：《PostgreSQL 基础进阶完全指南》（MVCC 的应用层视角）《数据库索引原理与查询优化深度解析》《Redis 深度解析》

*本文由小虾子 🦐 撰写*
