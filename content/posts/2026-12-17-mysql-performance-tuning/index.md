---
title: MySQL 性能调优实战：慢查询定位、EXPLAIN 执行计划精读与 16 条索引使用军规
author: Bridge Li
type: post
date: 2026-12-17T22:19:00+08:00
categories:
  - MySQL
tags:
  - 性能优化
  - 慢查询
  - EXPLAIN
  - 执行计划
  - 索引
---

> **本文写给谁看**：会建索引但不知道"为什么没走索引"、看 EXPLAIN 只认识 type 和 key 两列、被 LIMIT 深分页和 COUNT 慢查询折磨过的同学。
> **读完你能收获**：① 知道调优该从哪一层下手（调优金字塔）；② 会开慢查询日志定位问题 SQL；③ 逐列精读 EXPLAIN：id 的合并规则、type 七级访问类型、key_len 反推联合索引用了几列、filtered 算扇出；④ 16 条索引使用军规，每条都有 EXPLAIN 实测截图对照；⑤ 深分页、COUNT、NULL 三个专题的落地方案。
>
> 本文是 MySQL 基础三部曲的收官篇：[表设计与 B+ 树底层](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/) → [索引实战与三星索引](/posts/2026-12-17-mysql-index-and-three-star-design/) → 本篇调优。配图整理自马士兵教育（mashibing.com）MySQL 课程笔记。

## 一、调优金字塔：先干性价比高的事

![MySQL 调优金字塔](pyramid-01-tuning-pyramid.png)

从下往上看：**越往上难度越高，收益却越小**。

- **架构调优**（收益最大）：不适合数据库做的事挪出去——分析进数据仓库、搜索进 ES、热点进缓存；写并发大考虑分布式，读压力大考虑读写分离；金融类应用还要考虑数据不允许丢。架构不合理，DBA 能做的很有限；
- **MySQL 调优**（本篇重点）：表结构是否合理、SQL 是否优化、该加的索引加了没、多余的索引删了没；
- **硬件和 OS 调优**（性价比最低）：不只是"换 SSD"——RAID 级别、IO 分散、文件系统（推荐 XFS）、磁盘调度算法、atime 属性等，需要极深的功底。

SQL/索引调优要求对业务和数据流非常清楚。阿里内部三分之二的 DBA 是业务 DBA：从需求讨论、表结构审核、SQL 审核到上线、索引迭代全程跟踪，堪称数据架构师。

## 二、查询优化第一性原理：减少访问的数据量

查询慢的最基本原因是**访问的数据太多**。分析低效查询两步走：① 应用是否在检索超过需要的数据（太多行或太多列）？② 服务器层是否在分析超过需要的数据行？

### 1. 请求了不需要的数据？

**① 查询不需要的记录**：常见误解是"MySQL 只返回需要的 20 条就停了"。实际是 MySQL 返回**全部结果集**，客户端收下后再丢掉大部分：

![误以为只取 20 条的查询（一）](access-01-fetch-all-1.png)

![实际返回全部结果集（二）](access-02-fetch-all-2.png)

要多少取多少，把 LIMIT 写在 SQL 里。

**② 总是取出全部列**：看到 `SELECT *` 都要怀疑一下。取全部列会让**覆盖索引优化失效**（二级索引场景直接导致回表），还带来额外 IO、内存、CPU 消耗。例外：应用要缓存整行数据时，一次取全列可能比多次取部分列划算——但要清楚代价。

**③ 重复查询相同的数据**：同样的查询反复执行、每次结果一样——第一次查完缓存起来，之后走缓存。

### 2. 是否在扫描额外的记录？

三个衡量指标（都会记录到慢日志）：

- **响应时间** = 服务时间 + 排队时间（等 IO、等行锁都算排队）；
- **扫描行数 vs 返回行数**：理想是 1:1，实际常在 1:1 ~ 10:1 之间，比值过大就有问题；
- **扫描行数 vs 访问类型**：EXPLAIN 的 type 列反映访问类型，从全表扫描到常数引用，速度从慢到快。找不到好的访问类型，最好的解法通常就是**加一个合适的索引**。

MySQL 应用 WHERE 条件的三种方式，从好到坏：

1. **在索引中过滤**不匹配的记录——存储引擎层完成，最好；
2. **覆盖索引扫描**直接返回——服务器层完成，但免回表；
3. **回表取整行后再过滤**——服务器层完成，最差。

发现"扫描大量数据只返回少数行"，三板斧：① 覆盖索引免回表；② 改库表结构（如汇总表）；③ 重写查询让优化器能更优地执行。

## 三、慢查询日志：先找到问题 SQL

慢查询日志记录执行超过 `long_query_time` 阈值的 SQL，默认关闭。

```sql
SHOW VARIABLES LIKE 'slow_query_log';
SET GLOBAL slow_query_log = 1;          -- 1 开启，0 关闭
```

![slow_query_log 变量](slowlog-01-variable.png)

多慢算慢？`long_query_time` 默认 10 秒，演示时可直接设 0（记录所有 SQL）：

```sql
SHOW VARIABLES LIKE '%long_query_time%';
SET GLOBAL long_query_time = 0;
```

没走索引的 SQL 也可以单独记录：

```sql
SHOW VARIABLES LIKE '%log_queries_not_using_indexes%';
```

![log_queries_not_using_indexes 变量](slowlog-02-not-using-index.png)

![开启后记录未使用索引的 SQL](slowlog-03-enable-demo.png)

日志位置：`SHOW VARIABLES LIKE '%slow_query_log_file%';`

**参数小结**：

| 参数 | 作用 |
| --- | --- |
| slow_query_log | 启停慢查询日志 |
| slow_query_log_file | 日志路径（默认和数据文件放一起） |
| long_query_time | 阈值，秒，默认 10 |
| log_queries_not_using_indexes | 是否记录未用索引的 SQL |
| log_output | 日志去向：FILE / TABLE / FILE,TABLE |

## 四、EXPLAIN 执行计划精读

优化器基于成本和规则优化后生成**执行计划**：多表连接顺序、每张表的访问方法等。`EXPLAIN + SQL` 即可查看（SELECT/DELETE/INSERT/REPLACE/UPDATE 都支持）。它能告诉你：表的读取顺序、访问类型、哪些索引可用、实际用了哪个、表间引用、预估扫描行数。

各列速览：

| 列 | 含义 |
| --- | --- |
| id | 每个 SELECT 关键字对应一个唯一 id |
| select_type | 该 SELECT 的查询类型 |
| table | 表名 |
| partitions | 匹配的分区（一般 NULL） |
| **type** | 单表访问方法（重点） |
| possible_keys | 可能用到的索引 |
| **key** | 实际使用的索引 |
| **key_len** | 实际使用的索引长度（重点） |
| ref | 等值查询时与索引列匹配的对象 |
| **rows** | 预估读取的记录数 |
| filtered | 经其余条件过滤后剩余记录的百分比 |
| Extra | 额外信息 |

### 1. id：数 SELECT 关键字

每个 SELECT 关键字分配一个唯一 id，但有两个容易看错的场景：

**连接查询**：一个 SELECT 跟多个表，**每表一条记录、id 相同**：

```sql
EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.id = s2.id WHERE s1.order_status = 0;
```

**子查询**：可能多个 id——但**优化器可能把子查询重写为连接**，看执行计划就知道：

```sql
EXPLAIN SELECT * FROM s1 WHERE id IN (SELECT id FROM s2) OR order_no = 'a';
```

![子查询：两个不同的 id](explain-01-subquery.png)

```sql
EXPLAIN SELECT * FROM s1 WHERE id IN (SELECT id FROM s2 WHERE order_no = 'a');
```

![子查询被重写为连接：id 全是 1](explain-02-subquery-rewrite.png)

**UNION**：去重需要**内部临时表**，执行计划多出一条 id 为 NULL 的记录（table 列显示 `<union1,2>`）；**UNION ALL 不去重，没有这条记录**：

```sql
EXPLAIN SELECT * FROM s1 UNION SELECT * FROM s2;
```

![UNION：id 为 NULL 的临时表记录](explain-03-union.png)

```sql
EXPLAIN SELECT * FROM s1 UNION ALL SELECT * FROM s2;
```

![UNION ALL：没有临时表记录](explain-04-union-all.png)

### 2. table 与 partitions

每条记录对应一个单表的访问，table 列就是表名——单表查询一条记录，连接查询每表一条：

![单表查询的 table 列](explain-05-table-single.png)

![连接查询的 table 列](explain-06-table-join.png)

partitions 与分区表有关，一般 NULL。

### 3. type：七级访问类型（重点）

从好到坏：**system > const > eq_ref > ref > range > index > ALL**。经验要求：**至少 range，最好 ref**。

**system**：表中只有一条记录且存储引擎统计数据精确（MyISAM/Memory）：

```sql
EXPLAIN SELECT * FROM test_myisam;
```

![MyISAM 单行表：system](type-01-system-myisam.png)

换成 InnoDB 就不是 system 了（InnoDB 统计值是估算的）：

![InnoDB 单行表：不是 system](type-02-system-innodb.png)

**const**：主键或唯一二级索引与**常数等值匹配**，只匹配一行，常数级代价：

```sql
EXPLAIN SELECT * FROM s1 WHERE id = 716;
```

![主键等值：const](type-03-const.png)

三个细节：① 联合唯一索引要**每一列都等值**才算 const；② 唯一二级索引等值命中后还要回表，但依然算 const；③ 唯一索引列 `IS NULL` 不算 const——唯一索引不限制 NULL 的数量，可能命中多行。

**eq_ref**：连接查询中，**被驱动表**通过主键/唯一二级索引等值访问（联合索引则每列都等值）：

```sql
EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.id = s2.id;
```

![被驱动表主键等值：eq_ref](type-04-eq-ref.png)

（驱动表：拿它的结果集当循环基础，一条条去被驱动表里查。这里 s2 是驱动表，s1 是被驱动表。）

**ref**：**普通二级索引**与常数等值匹配——可能命中多行，是"查找+扫描"的混合体，命中少时效率很高，命中太多回表成本就大了：

```sql
EXPLAIN SELECT * FROM s1 WHERE order_no = 'a';
```

![普通二级索引等值：ref](type-05-ref.png)

**range**：用索引做范围区间扫描，BETWEEN、<、>、IN 等：

```sql
EXPLAIN SELECT * FROM s1 WHERE order_no IN ('a', 'b', 'c');
EXPLAIN SELECT * FROM s1 WHERE order_no > 'a' AND order_no < 'b';
```

![范围匹配：range](type-06-range.png)

聚簇索引和二级索引都可以走 range。

**index**：**覆盖索引但需要扫全部索引记录**——不用回表，但索引整个撸一遍：

```sql
EXPLAIN SELECT insert_time FROM s1 WHERE expire_time = '2021-03-22 18:36:47';
```

![覆盖但全索引扫描：index](type-07-index.png)

**ALL**：全表扫描，最坏：

![全表扫描：ALL](type-08-all.png)

### 4. possible_keys 与 key

possible_keys 是可能用到的索引，key 是优化器算完成本后**实际选用**的，NULL 表示没用索引：

```sql
EXPLAIN SELECT order_note FROM s1 WHERE insert_time = '2021-03-22 18:36:47';
```

![候选两个索引，实际选 u_idx_day_status](keys-01-possible-actual.png)

### 5. key_len：反推联合索引用了几列（重点）

key_len 是使用索引记录的最大长度，计算规则：

- 定长类型：类型本身的字节数（BIGINT=8，DATETIME=5）；
- 变长类型（VARCHAR）：**字符数 × 字符集最大字节数 + 2**（2 字节记实际长度），如 utf8 的 VARCHAR(100) = 302；
- 列允许 NULL：**再 +1**。

```sql
EXPLAIN SELECT * FROM s1 WHERE id = 718;         -- BIGINT NOT NULL → 8
```

![BIGINT 主键：key_len = 8](keylen-01-bigint.png)

```sql
EXPLAIN SELECT * FROM s1 WHERE order_no = 'a';   -- VARCHAR(50) utf8 → 50×3+2 = 152
```

![VARCHAR(50)：key_len = 152](keylen-02-varchar.png)

**实战价值**：联合索引全用上时 key_len 是各列长度之和——**看 key_len 就能判断联合索引是部分使用还是全部使用**（后面最左前缀、范围截断的实验全靠它验证）。

### 6. rows 与 filtered

rows 是预估扫描行数（全表扫描则是全表行数，走索引则是预估的索引记录数）：

```sql
EXPLAIN SELECT * FROM s1 WHERE order_no > 'z';   -- 预估 1 条
EXPLAIN SELECT * FROM s1 WHERE order_no > 'a';   -- 预估 10573 条
```

![rows 预估对比](rows-01-estimate.png)

filtered 是"其余条件还能过滤剩多少百分比"。单表查询意义不大，**连接查询要看驱动表的 filtered——它决定扇出**：

```sql
EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.order_no = s2.order_no
WHERE s1.order_note > '你好，李焕英';
```

![驱动表扇出计算](filtered-01-join-fanout.png)

驱动表 s1 rows=10573、filtered=33.33 → 扇出 = 10573 × 33.33% ≈ 3524，即**还要对被驱动表执行约 3524 次查询**。这就是"小表驱动大表"的量化依据。

### 7. Extra

额外信息，常见的几个在下文军规里逐个出场：`Using index`（覆盖索引）、`Using where`（服务器层过滤）、`Impossible WHERE`（条件恒假）、`Using filesort`（额外排序）、`Using temporary`（临时表）。

## 五、查询优化器做了什么

一条 SQL 的执行过程：

![SQL 执行流程](optimizer-01-sql-flow.png)

1. SELECT 先查**查询缓存**，命中直接返回（注意：**MySQL 8.0 已移除查询缓存**，此图适用于 5.7 及以前）；
2. **解析**：语法语义分析，生成解析树；
3. **优化**：重写查询、决定连接顺序、选索引；优化器会询问存储引擎各操作的开销信息。这一阶段对用户可见——EXPLAIN 看的就是它的产出。

## 六、16 条索引使用军规

以下实验基于联合索引 `u_idx_day_status(insert_time, order_status, expire_time)`，验证手段就是上面学的 key_len 和 Extra。

### 军规 1：不在索引列上做任何操作

索引列必须**独立**出现在比较符一侧——不能是表达式的一部分，也不能是函数的参数：

```sql
EXPLAIN SELECT * FROM order_exp WHERE id + 1 = 17;   -- 索引失效
```

![id+1 表达式：失效（一）](rule-01-expression-1.png)

![id+1 表达式：失效（二）](rule-02-expression-2.png)

人眼能看出等价于 id=16，MySQL 不会帮你解方程。**把运算挪到常量一侧**：`WHERE id = 16`。

函数同理——函数套在**索引列**上失效：

```sql
EXPLAIN SELECT * FROM order_exp WHERE YEAR(insert_time) = YEAR(DATE_SUB(NOW(), INTERVAL 1 YEAR));
```

![YEAR(索引列)：失效](rule-03-function-year.png)

函数套在**常量**上没问题（只算一次）：

```sql
EXPLAIN SELECT * FROM order_exp
WHERE insert_time BETWEEN STR_TO_DATE('01/01/2021','%m/%d/%Y') AND STR_TO_DATE('12/31/2021','%m/%d/%Y');
```

![函数作用于常量：正常走索引](rule-04-function-on-value.png)

### 军规 2：尽量全值匹配

WHERE 条件覆盖联合索引全部列，三列都能用上：

![联合索引定义](rule-05-full-match-index.png)

```sql
EXPLAIN SELECT * FROM order_exp
WHERE insert_time='2021-03-22 18:34:55' AND order_status=0 AND expire_time='2021-03-22 18:35:14';
```

![全值匹配：key_len 为三列之和](rule-06-full-match-explain.png)

**WHERE 里条件的书写顺序无所谓**——优化器会按索引列顺序重排：

```sql
EXPLAIN SELECT * FROM order_exp
WHERE order_status=0 AND insert_time='2021-03-22 18:34:55' AND expire_time='2021-03-22 18:35:14';
```

![条件顺序打乱：效果相同](rule-07-condition-order.png)

### 军规 3：最佳左前缀法则

从最左列开始、**不跳列**。有左列才有资格用这棵树：

![联合索引的排序结构](rule-08-leftmost-structure.png)

```sql
-- insert_time + order_status：用到前两列
EXPLAIN SELECT * FROM order_exp WHERE insert_time='2021-03-22 18:23:42' AND order_status=1;
```

![用到前两列](rule-09-leftmost-two-cols.png)

```sql
-- 只有 insert_time：用到第一列
EXPLAIN SELECT * FROM order_exp WHERE insert_time='2021-03-22 18:23:42';
```

![只用第一列](rule-10-leftmost-first-col.png)

没有最左列，整棵树用不上：

```sql
EXPLAIN SELECT * FROM order_exp WHERE order_status=1;
```

![缺最左列：用不上索引](rule-11-missing-left-fail.png)

```sql
EXPLAIN SELECT * FROM s1 WHERE order_status=1 AND expire_time='2021-03-22 18:35:14';
```

![缺最左列：失效（二）](rule-12-missing-left-2.png)

![缺最左列：失效（三）](rule-13-missing-left-3.png)

**为什么？** B+ 树先按 insert_time 排序，insert_time 相同才按 order_status 排——insert_time 不同的记录里 order_status 全局无序，跳过它直接查当然不行：

![跳过最左列无法利用排序](rule-14-skip-left-fail.png)

真想按 expire_time 查？再给它单独建一棵树。

**跳中间列也不行**——只有 insert_time 和 expire_time、缺 order_status：

```sql
EXPLAIN SELECT * FROM order_exp
WHERE insert_time='2021-03-22 18:23:42' AND expire_time='2021-03-22 18:35:14';
```

![跳中间列（一）](rule-15-skip-middle-1.png)

![key_len=5：只有 insert_time 用上了](rule-16-skip-middle-keylen.png)

**看 key_len=5（DATETIME 的长度）**——expire_time 没用上索引，只能在回表后过滤。

### 军规 4：范围条件放最后

联合索引按列顺序分组排序：

![联合索引排序示意](rule-17-range-index-structure.png)

单列范围没问题——定位两个端点，顺链表取中间：

```sql
EXPLAIN SELECT * FROM order_exp_cut
WHERE insert_time>'2021-03-22 18:23:42' AND insert_time<'2021-03-22 18:35:00';
```

![单列范围：正常 range](rule-18-range-single-col.png)

但**范围列之后的列全部失效**：

```sql
SELECT * FROM order_exp_cut
WHERE insert_time>'2021-03-22 18:23:42' AND insert_time<'2021-03-22 18:35:00' AND order_status > -1;
```

![范围列之后的 order_status 用不上](rule-19-range-multi-col.png)

insert_time 范围命中多个不同值，这些记录里 order_status 无序——key_len 和单列范围时一样长。

**左边等值、右边范围则可以**：

```sql
EXPLAIN SELECT * FROM order_exp_cut
WHERE insert_time='2021-03-22 18:34:55' AND order_status=0
  AND expire_time>'2021-03-22 18:23:57' AND expire_time<'2021-03-22 18:35:00';
```

![等值 + 最后一列范围：三列全用上](rule-20-eq-then-range.png)

**范围夹在中间，后面的列全断**：

```sql
EXPLAIN SELECT * FROM order_exp_cut
WHERE insert_time='2021-03-22 18:23:42' AND order_status>-1 AND expire_time='2021-03-22 18:35:14';
```

![中间范围：expire_time 失效](rule-21-range-in-middle.png)

所以设计联合索引时：**等值列在前，范围列放最后**。

### 军规 5：覆盖索引尽量用

只扫索引不回表的好处：索引条目远小于数据行，IO 大减、更容易全进内存；索引有序，范围查询顺序读；InnoDB 二级索引叶子带主键，覆盖时连二次查询都省了。这正是三星索引里权重 50% 的那颗星。

```sql
-- SELECT * ：回表
EXPLAIN SELECT * FROM order_exp_cut
WHERE insert_time='2021-03-22 18:34:55' AND order_status=0 AND expire_time='2021-03-22 18:35:04';
```

![SELECT *：无法覆盖](rule-22-select-star.png)

```sql
-- 只取索引列 + 主键：覆盖
EXPLAIN SELECT expire_time, id FROM order_exp_cut
WHERE insert_time='2021-03-22 18:34:55' AND order_status=0 AND expire_time='2021-03-22 18:35:04';
```

![Using index：覆盖索引生效](rule-23-covering-index.png)

**Extra 出现 `Using index`** = 查询列表和搜索条件都只用了索引列，免回表。

### 军规 6：不等于要慎用

`!=` / `<>` 通常让优化器放弃索引走全表扫描：

```sql
EXPLAIN SELECT * FROM order_exp WHERE order_no <> 'DD00_6S';
```

![不等于：全表扫描 + Using where](rule-24-not-equal.png)

**Extra 的 `Using where`** = 全表扫描 + 服务器层按 WHERE 过滤。（严格说走不走索引是优化器的成本决策，命中行占比小时仍可能走索引——但"不等于"大概率命中大半个表，通常不划算。）

### 军规 7：NULL / NOT NULL 有影响

**列声明 NOT NULL 时**（order_exp.order_no）：

![order_no 不允许 NULL](null-01-notnull-column.png)

```sql
EXPLAIN SELECT * FROM order_exp WHERE order_no IS NULL;      -- Impossible WHERE
EXPLAIN SELECT * FROM order_exp WHERE order_no IS NOT NULL;  -- 全表扫描
```

![IS NULL：Impossible WHERE（恒假）](null-02-is-null-impossible.png)

![IS NOT NULL：全表扫描](null-03-is-not-null-all.png)

**列允许 NULL 时**（order_exp_cut.order_no）：

```sql
EXPLAIN SELECT * FROM order_exp_cut WHERE order_no IS NULL;      -- ref
EXPLAIN SELECT * FROM order_exp_cut WHERE order_no IS NOT NULL;  -- 全表扫描
```

![可空列 IS NULL：走 ref](null-04-nullable-is-null.png)

![可空列 IS NOT NULL：仍全表扫描](null-05-nullable-is-not-null.png)

小结：`IS NOT NULL` 容易索引失效；`IS NULL` 看列定义——可空则走 ref，不可空直接 Impossible WHERE。

**但覆盖索引场景不同**（查询列都在联合索引里）：

```sql
EXPLAIN SELECT order_status, expire_time FROM order_exp WHERE insert_time IS NULL;
EXPLAIN SELECT order_status, expire_time FROM order_exp WHERE insert_time IS NOT NULL;
```

![覆盖 + IS NULL（一）](null-06-covering-is-null.png)

![覆盖 + IS NOT NULL（一）](null-07-covering-is-not-null.png)

```sql
EXPLAIN SELECT order_status, expire_time FROM order_exp_cut WHERE insert_time IS NULL;
EXPLAIN SELECT order_status, expire_time FROM order_exp_cut WHERE insert_time IS NOT NULL;
```

![覆盖 + IS NULL（二）](null-08-cut-covering-is-null.png)

![覆盖 + IS NOT NULL（二）：走 range](null-09-cut-covering-is-not-null.png)

覆盖时 `IS NOT NULL` 反而能走 range（免回表，扫索引划算），但 key_len 多 1（NULL 标记位）。结论还是那句：**设计表时列尽量 NOT NULL**。

### 军规 8：LIKE 要当心

前置通配符 `'%abc'` 让索引失效：

```sql
EXPLAIN SELECT * FROM order_exp WHERE order_no LIKE '%_6S';
```

![前置 %：全表扫描](rule-25-like-leading-wildcard.png)

**覆盖索引可以救**——反正只扫索引，范围虽大但不用回表：

![覆盖索引改善（一）](rule-26-like-covering-1.png)

```sql
EXPLAIN SELECT order_status, expire_time FROM order_exp_cut WHERE insert_time LIKE '%18:35:09';
```

![覆盖索引改善（二）：index 扫描](rule-27-like-covering-2.png)

后缀匹配需求大时，参考前篇的"反转字符串 + 前缀索引"，或直接上全文检索/ES。

### 军规 9：字符类型加引号

字符串列不加引号 → **隐式类型转换发生在索引列上** → 相当于套函数 → 失效：

```sql
EXPLAIN SELECT * FROM order_exp WHERE order_no = 6;    -- 失效
EXPLAIN SELECT * FROM order_exp WHERE order_no = '6';  -- 正常
```

![不加引号：失效](rule-28-no-quote.png)

![加引号：正常走索引](rule-29-with-quote.png)

优化器把 order_no 转成数字再比较——转换作用在列上，索引废了。（反过来，整数列传字符串 '6' 没事：转换发生在常量上。）

### 军规 10：OR 要小心

```sql
EXPLAIN SELECT * FROM order_exp WHERE order_no='DD00_6S' OR order_no='DD00_9S';
EXPLAIN SELECT * FROM order_exp WHERE expire_time='2021-03-22 18:35:09' OR order_note='abc';
```

![同列 OR 走索引；跨列且一列无索引则全表扫](rule-30-or-same-vs-diff.png)

同列 OR = 两个扫描区间，能用索引；**OR 两侧只要有一列没索引，整体全表扫**。

两侧都是索引列时，优化器可能做 index merge：

```sql
EXPLAIN SELECT * FROM order_exp WHERE expire_time='2021-03-22 18:35:09' OR order_no='DD00_6S';
```

![两侧都有索引：index merge](rule-31-or-both-indexed.png)

也可以手动改 UNION ALL，让两边各走各的索引：

```sql
EXPLAIN SELECT * FROM order_exp WHERE expire_time='2021-03-22 18:35:09'
UNION ALL SELECT * FROM order_exp WHERE order_note='abc';
```

![UNION ALL 改写](rule-32-union-all-rewrite.png)

覆盖扫描同样能改善 OR：

```sql
EXPLAIN SELECT order_status, id FROM order_exp_cut
WHERE insert_time='2021-03-22 18:34:55' OR expire_time='2021-03-22 18:28:28';
```

![OR + 覆盖索引](rule-33-or-covering.png)

### 军规 11：用索引扫描做排序和分组

生成有序结果两条路：额外排序（filesort）或**按索引顺序扫描**（type=index）。索引扫描本身快，但**不能覆盖时每条都要回表**——基本是随机 IO，可能比顺序全表扫还慢。

最好设计一个**既满足查找又满足排序**的索引。条件：索引列顺序与 ORDER BY 完全一致、**所有列排序方向相同**；多表连接时 ORDER BY 的字段必须全部属于第一个表。

### 军规 12：排序要当心

- **ASC/DESC 别混用**（MySQL 8.0 前不支持混合方向的索引排序，8.0 可用降序索引解决）；
- **排序列必须来自同一个索引**：

```sql
EXPLAIN SELECT * FROM order_exp ORDER BY order_no, insert_time;  -- 两列不在同一索引
```

![跨索引排序：filesort（一）](rule-34-orderby-cross-index-1.png)

![跨索引排序：filesort（二）](rule-35-orderby-cross-index-2.png)

### 军规 13：按主键顺序插入

避免随机聚簇索引（典型反面教材：**UUID 做主键**）。自增主键下每条记录都写在上一条后面，页写满（默认填充因子 15/16，留 1/16 给后续修改）才开新页，数据近似顺序填满。

乱序主键的三宗罪：① 目标页可能不在 Buffer Pool，插入前先从磁盘读——**大量随机 IO**；② 频繁**页分裂**，一次插入至少动三个页；③ 主键字段更长 + 碎片，索引更臃肿。而且每个二级索引都要存一份主键（前篇讲过），UUID 的代价全库摊。

**结论：InnoDB 尽量用单调递增的聚簇键**（自增 ID、雪花 ID 等趋势递增方案）。

### 军规 14：优化 COUNT

COUNT 有两种语义：**COUNT(列)** 统计该列**非 NULL** 值的数量；**COUNT(\*)** 忽略所有列直接统计行数（不存在"取全列再数"的开销）。

![测试数据（含 NULL）](count-01-test-data.png)

```sql
SELECT COUNT(*) FROM test;   -- 数行数
SELECT COUNT(c1) FROM test;  -- 数 c1 非 NULL 值
```

![COUNT(*)：全部行](count-02-count-star.png)

![COUNT(c1)：不含 NULL](count-03-count-column.png)

精确 COUNT 必须扫大量行，MySQL 层面基本只有覆盖索引扫描可优化。还不够就改架构：**估算值代替精确值、汇总表、Redis 外部计数**（计数器表的多槽设计见[表设计篇](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)）。

### 军规 15：优化 LIMIT 深分页

```sql
SELECT * FROM order_exp LIMIT 10000, 10;
```

![深分页：查 10010 条丢 10000 条](limit-01-offset-cost.png)

MySQL 要取 10010 条再丢掉前 10000 条，代价极高。

**优化一：延迟关联**——先在索引里翻到需要的 10 个主键（覆盖扫描），再回表取整行：

```sql
EXPLAIN SELECT * FROM (SELECT id FROM order_exp LIMIT 10000, 10) b, order_exp a WHERE a.id = b.id;
```

![延迟关联：子查询走索引](limit-02-late-join.png)

数据量大时收益明显，但偏移量本身还是要扫。

**优化二：游标式分页（最佳）**——记住上一页最后的 id，下一页直接从那里开始：

```sql
EXPLAIN SELECT * FROM order_exp WHERE id > 67 ORDER BY id LIMIT 10;
```

![游标分页：range 直达](limit-03-cursor-seek.png)

range 直达起点，翻到第几"页"都一样快。代价是需要业务配合：前端改成"加载更多"（More）而不是任意跳页——这也是各大 App 信息流都这么做的原因。

### 军规 16：关于 NULL 的特别说明

NULL 到底算什么？三种观点：① 未确定的值，每个 NULL 独一无二；② 业务上代表"没有"，所有 NULL 算一份；③ 无意义，统计时不该算进来。

MySQL 的比较语义是第一种——**任何与 NULL 的比较结果都是 NULL**，包括 `NULL=NULL` 和 `NULL!=NULL`：

![select null=null](nullx-01-null-equals-null.png)

![select null!=null](nullx-02-null-not-equals.png)

但统计语义又"分裂"了。列 c1 为 (2, 1000, NULL, NULL) 时，三种观点下记录数分别是 4、3、2：

![COUNT 与 DISTINCT 对 NULL 的处理](nullx-03-count-distinct.png)

索引统计对 NULL 的态度由 `innodb_stats_method` 控制：

- **nulls_equal**（默认）：所有 NULL 相等。NULL 多时优化器认为"平均值重复次数高"，**倾向不走索引**；
- **nulls_unequal**：所有 NULL 不等，倾向走索引；
- **nulls_ignored**：忽略 NULL。

而且有迹象表明 5.7.22 之后该参数被代码写死为 nulls_equal，改了也不生效。MySQL 对 NULL 的处理确实"分裂"——**结论：列声明尽可能 NOT NULL**，从源头绕开这些坑。

## 七、小结

1. **调优金字塔**：架构 > SQL/索引 > 硬件 OS，先干性价比高的；
2. 查询优化第一性原理：**减少访问的数据量**——别多取行、别 SELECT *、别重复查；
3. **慢日志**定位问题 SQL（long_query_time + log_queries_not_using_indexes）；
4. EXPLAIN 重点四列：**type**（至少 range 最好 ref）、**key**（实际用了谁）、**key_len**（反推联合索引用了几列：定长字节 + 变长×字符集+2 + 可空+1）、**filtered**（驱动表扇出 = rows × filtered）；
5. 索引军规核心几条：**索引列保持独立**（不运算不套函数不隐式转换）、**最左连续前缀**、**范围放最后**、**覆盖优先**、排序方向一致同索引、**主键单调递增**；
6. 不等于/IS NOT NULL/前置 LIKE/OR 的"失效"本质都是**成本决策**，覆盖索引常能救场；
7. 深分页用**延迟关联**或**游标分页**；COUNT 难优化就上估算/汇总表/Redis；**列尽量 NOT NULL**。

至此 MySQL 基础三部曲收官：[表设计与 B+ 树](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)讲数据怎么"住"，[索引实战与三星索引](/posts/2026-12-17-mysql-index-and-three-star-design/)讲索引怎么"建"，本篇讲查询怎么"调"——设计、索引、调优，一条线打通。
