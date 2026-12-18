---
title: MySQL 索引实战：聚簇、回表、覆盖索引，到三星索引设计
author: Bridge Li
type: post
date: 2026-12-17T22:20:00+08:00
categories:
  - MySQL
tags:
  - 索引
  - 聚簇索引
  - 回表
  - 覆盖索引
  - 三星索引
---

> **本文写给谁看**：知道"索引是 B+ 树"，但说不清"二级索引叶子节点存什么"、"回表为什么慢"、"联合索引怎么排顺序"，建索引全凭感觉的同学。
> **读完你能收获**：① 搞懂聚簇索引"索引即数据"的组织方式，以及二级索引 + 回表的完整链路；② 明白联合索引为什么只建一棵树、最左前缀的物理根源；③ 一套高性能建索引策略：类型要小、看选择性、前缀索引怎么定长度、多列索引怎么排顺序；④ 学会用"三星索引"框架评估和设计索引，并理解三颗星不可兼得时怎么取舍。
>
> 本文是 [MySQL 表设计与索引底层](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)的续篇——前篇讲"B+ 树为什么长这样"，这一篇讲"InnoDB 怎么用它、我们怎么建好它"。配图整理自马士兵教育（mashibing.com）MySQL 课程笔记。

## 一、聚簇索引：索引即数据，数据即索引

前篇说过 B+ 树叶子节点放数据，但放的是什么数据？InnoDB 的答案是：**用表的主键构造一棵 B+ 树，把整张表的行记录全部放在这棵树的叶子节点里**——这就是聚簇索引（聚集索引）。

- 叶子节点就是**数据页**，存的是**完整的每行记录**；
- 所谓"索引即数据，数据即索引"；
- 主键只有一套，所以**每张表只能有一个聚簇索引**。

![聚簇索引结构：主键构造 B+ 树](cluster-01-structure.png)

![数据页存放完整行记录](cluster-02-data-page.png)

![叶子节点间串联，页内记录有序](cluster-03-leaf-records.png)

两个直接的好处：① 通过聚簇索引一次拿到**完整整行**；② **主键的排序查找和范围查找非常快**（叶子有序成链）。

**没定义主键怎么办？** MySQL 先找一个唯一性索引顶上；连唯一索引都没有，就创建一个隐含的 RowID 列做主键来建聚簇索引。总之，聚簇索引一定存在。

## 二、二级索引与回表：两棵 B+ 树的接力

聚簇索引只在搜索条件是主键时才好使——数据是按主键排序的。想按别的列查，就要建**辅助索引（二级索引、非聚集索引）**。

二级索引的叶子节点**不放整行数据**，只放两样东西：**索引列的键值 + 一个"书签"（bookmark）**。这个书签就是对应行的**主键值**——告诉 InnoDB 去哪儿拿完整数据。

![二级索引叶子节点：键值 + 书签（主键）](secondary-01-bookmark.png)

比如给 note 列建索引 `index(note)`，叶子节点里存的就是 (note, 主键)：

![index(note) 的叶子节点内容](secondary-02-leaf-key-pk.png)

### 回表

于是按二级索引查完整记录的链路是：**遍历二级索引 B+ 树拿到主键 → 再走聚簇索引 B+ 树拿整行**。两棵树各查一遍，这个过程就叫**回表**。

![回表：一次二级索引 + 一次聚簇索引](backtable-01-two-trees.png)

**为什么不直接把整行放进二级索引叶子节点，省掉回表？** 因为每建一个索引就要把全表记录拷贝一遍，太浪费空间；而且数据每次变更都要在所有索引里同步改一遍，写性能崩掉。

**回表的代价决定优化器的选择**：需要回表的记录越多，二级索引越不划算。查询优化器会根据表的统计数据估算回表行数——回表少就走"二级索引 + 回表"，回表多（比如要查大半张表）宁愿**全表扫描**（顺序 IO），这也呼应了前篇"顺序 IO 远快于随机 IO"的结论：大量回表就是大量随机读。

## 三、联合索引：一棵树，多级排序

索引可以由多个列组合而成，如 `index(a,b)`，称联合索引/复合索引。

**关键认知：建一个联合索引只建一棵 B+ 树**；而分别建 `index(a)`、`index(b)` 是两棵树。`index(note,b)` 的排序规则是：

1. 先按 note 列排序；
2. note 相同的记录，再按 b 列排序。

![联合索引的排序结构](composite-01-sort-order.png)

**最左前缀法则的物理根源就在这**：b 列只在 note 相同的局部范围内有序，全局无序——跳过 note 直接查 b，这棵树的排序帮不上忙。

## 四、覆盖索引：不回表的查询

如果查询要的列**恰好都在二级索引里**（索引列 + 主键），从二级索引就能拿全数据，不用回表——这就是**覆盖索引（covering index / 索引覆盖）**。

![覆盖索引：无需回表](covering-01-no-backtable.png)

二级索引远小于聚簇索引，覆盖扫描能省下大量 IO。注意：**覆盖索引不是一种索引类型**，而是一种"查询恰好被索引覆盖"的使用效果。`EXPLAIN` 里 Extra 列出现 `Using index` 就是它。

## 五、自适应哈希索引（AHI）：InnoDB 自己开的小灶

B+ 树查找次数取决于树高，生产环境一般 3~4 层，即 3~4 次 IO。InnoDB 内部会监控索引的使用，发现某个索引经常被等值访问（热点），就**自动**为它建一个哈希索引——**自适应哈希索引（Adaptive Hash Index, AHI）**。之后同样的查询直接 hash 定位，一次到位。

- 哈希函数用除法散列，冲突用链表；
- **只能等值查询**，范围查询用不上；
- **完全由数据库自建自用，人工无法干预**（只能整体开关）。

用 `SHOW ENGINE INNODB STATUS` 观察，INSERT BUFFER AND ADAPTIVE HASH INDEX 段里有 hash searches/s 与 non-hash searches/s，两者比值可以大致评估 AHI 的收益：

![show engine innodb status 中的哈希索引状态](ahi-01-engine-status.png)

参数 `innodb_adaptive_hash_index` 控制开关，默认开启：

![innodb_adaptive_hash_index 参数](ahi-02-parameter.png)

## 六、全文索引与倒排索引：LIKE '%x%' 的救星

全文检索（Full-Text Search）是把整篇文章中任意内容找出来的技术，ES、Solr 底层都是 Apache Lucene。用一个诗词表的例子看它解决什么问题：

| 朝代 | 作者 | 标题 | 诗词全文 |
| --- | --- | --- | --- |
| 唐 | 李白 | 静夜思 | 床前明月光，疑是地上霜。举头望明月，低头思故乡。 |
| 宋 | 李清照 | 如梦令 | 常记溪亭日暮，沉醉不知归路…… |

按朝代、作者查好办，建索引即可。但要**找包含"望"字的诗**呢？`LIKE '%望%'` 前置通配符让索引失效，只能全表逐条比对，数据量一大就不可接受。

解法是**倒排索引**：把文档中的关键字全部提取出来，保存"关键字 → 文档"的对应关系，再对关键字本身建索引排序。查"望"先查关键字索引，再顺藤摸瓜找到文档：

| 序号 | 关键字 | 蜀道难 | 静夜思 | 春台望 | 鹤冲天 |
| --- | --- | --- | --- | --- | --- |
| 1 | 望 | 有 | 有 | 有 | 有 |
| 2 | 上 | 有 | | | 有 |

InnoDB 从 1.2.x（对应 MySQL 5.6）开始支持全文索引，但 MySQL 毕竟是关系型数据库，全文检索限制多、架构支持弱（早期版本每表只能一个全文索引、不支持无单词分隔符的中日韩语言；5.7+ 已支持多个全文索引并内置 ngram 分词器支持中文）。**结论：了解原理即可，真要做搜索交给 ES。**

## 七、索引在查询中的两个常识

1. **一个索引就是一棵 B+ 树**，作用是快速定位、缩小扫描范围；
2. 一条 SELECT 一般**最多用一个二级索引**——WHERE 里写了多个二级索引条件也不会都用上（例外：优化器偶尔走 index merge 合并多个索引的结果，但效率通常不如一个设计良好的联合索引）。

所以别指望"每列各建一个索引让 MySQL 自己挑"，要按查询设计联合索引。

## 八、高性能建索引策略

### 1. 索引列的类型尽量小

能 MEDIUMINT 不 INT，能 INT 不 BIGINT。类型越小：比较越快（CPU 层面）、索引占空间越少、一个 16KB 数据页能放更多记录、IO 更少、Buffer Pool 能缓存更多页。

**这条对主键尤其重要**：聚簇索引存主键，**每个二级索引的叶子节点也都存一份主键**（书签）。主键小一号，所有索引跟着瘦身。这也是"用自增 INT/BIGINT 做主键，别用长字符串/UUID"的底层原因之一。

### 2. 看选择性：区分度高的列才配建索引

**选择性（离散性）= 不重复的索引值数（基数 cardinality）/ 表总行数**，范围 1/N ~ 1。唯一索引选择性为 1，最好；性别这种只有两三个值的列选择性极差——走索引也可能捞出一半数据，不如全表扫。

![person 表：哪列适合建索引](selectivity-01-person-table.png)

姓名列几乎不重复，最适合；性别重复度极高，最不适合。动手算一算：

```sql
SELECT COUNT(DISTINCT name)/COUNT(*) FROM person;
SELECT COUNT(DISTINCT sex)/COUNT(*)  FROM person;
SELECT COUNT(DISTINCT age)/COUNT(*)  FROM person;
SELECT COUNT(DISTINCT area)/COUNT(*) FROM person;
```

### 3. 前缀索引：长字符串的折中方案

BLOB、TEXT、很长的 VARCHAR 没法按全长建索引（受索引键长度限制），可以只取前 X 个字符：

```sql
ALTER TABLE tableName ADD INDEX (column(X));
```

**代价**：前缀索引**用不了 ORDER BY / GROUP BY，也做不了覆盖扫描**——索引里只有截断的值，排序和覆盖都无从谈起。

**X 取多少？** 用选择性逼近法：逐步加长前缀，算选择性，接近整列选择性就够了。案例：

![前缀索引案例表](prefix-01-case-table.png)

![案例数据（一）](prefix-02-sample-1.png)

![案例数据（二）](prefix-03-sample-2.png)

```sql
SELECT COUNT(DISTINCT LEFT(order_note,3))/COUNT(*)  AS sel3,
       COUNT(DISTINCT LEFT(order_note,4))/COUNT(*)  AS sel4,
       -- ……逐步加长到 15……
       COUNT(DISTINCT LEFT(order_note,15))/COUNT(*) AS sel15,
       COUNT(DISTINCT order_note)/COUNT(*)          AS total
FROM order_exp;
```

![各前缀长度的选择性对比](prefix-04-selectivity-result.png)

前缀越长选择性越高，但到 14、15 时已非常接近整列选择性，再长收益甚微——13~15 都是合理选择：

```sql
ALTER TABLE order_exp ADD KEY (order_note(14));
-- 查询语句不用改
SELECT * FROM order_exp WHERE order_note = 'xxxx';
```

顺带一提**后缀索引**：比如"找某域名的所有邮箱"，MySQL 原生不支持，可以把字符串**反转后存储**，再对反转列建前缀索引，用触发器或应用层维护。

### 4. 只为搜索、排序、分组的列建索引

给 WHERE 条件列、JOIN 连接列、ORDER BY / GROUP BY 列建索引；**只出现在 SELECT 列表里的列一般不用建**——除非为了凑覆盖索引。

排序为什么能用索引？看这条 SQL：

```sql
SELECT * FROM order_exp ORDER BY insert_time, order_status, expire_time;
```

![排序查询的执行情况](orderby-01-explain.png)

联合索引 `u_idx_day_status(insert_time, order_status, expire_time)` 本身就是按"先 insert_time、相同再 order_status、再 expire_time"排好序的——**直接顺着索引读就是有序结果**，省掉 filesort，再回表补齐其余列即可：

![联合索引天然满足排序顺序](orderby-02-index-structure.png)

### 5. 多列索引的列顺序

两个常见错误：**给每列各建独立索引**、**联合索引顺序拍脑袋**。

经验法则：**不考虑排序分组时，选择性最高的列放最前面**——最快地把 WHERE 过滤到最窄范围，对只用前缀列的查询也更友好。

但性能不只取决于选择性，还取决于**实际跑什么查询**：高频查询带 ORDER BY / GROUP BY 时，可能要按排序需求调整列顺序；甚至用相同的列、不同的顺序建两个索引，分别服务不同类型的查询。下一节的三星索引就是把这件事框架化。

## 九、三星索引：评估一个索引的"满分标准"

对一条查询而言，三星索引可能是它最好的索引。三颗星：

| 星 | 条件 | 解决的开销 | 权重 |
| --- | --- | --- | --- |
| ⭐ 一星 | 查询相关的索引行**相邻/足够近**（等值谓词列做索引开头，索引片尽量窄） | 扫描范围 | ~27% |
| ⭐⭐ 二星（排序星） | 索引中的数据顺序**与查询排序一致** | filesort | ~23% |
| ⭐⭐⭐ 三星（宽索引星） | 索引**包含查询所需全部列**（覆盖，免回表） | 随机 IO | ~50% |

**第三颗星最重**：漏掉一列就可能引入大量回表随机读。一星二星重要性相近，通常先保一星，再按业务调整。

### 实战一：能拿满三星的查询

```sql
CREATE TABLE customer (
    cno INT, lname VARCHAR(10), fname VARCHAR(10),
    sex INT, weight INT, city VARCHAR(10)
);
CREATE INDEX idx_cust ON customer (city, lname, fname, cno);

SELECT cno, fname FROM customer
WHERE lname = 'xx' AND city = 'yy' ORDER BY fname;
```

逐星验收：

- **一星 ✅**：等值谓词 city、lname 正好是索引开头两列，索引片缩到最窄；

![等值条件把索引片缩窄](star-01-narrow-slice.png)

- **二星 ✅**：city、lname 都等值固定后，fname 在索引里天然有序，ORDER BY 免排序；
- **三星 ✅**：SELECT 的 cno、fname 都在索引里，免回表。

![三星全部满足](star-02-three-star.png)

### 实战二：三星不可兼得，怎么取舍

```sql
CREATE TABLE test (
    id INT NOT NULL AUTO_INCREMENT,
    user_name VARCHAR(100) DEFAULT NULL,
    sex INT DEFAULT NULL,
    age INT DEFAULT NULL,
    c_date DATETIME DEFAULT NULL,
    PRIMARY KEY (id)
) ENGINE = INNODB AUTO_INCREMENT = 12 DEFAULT CHARSET = utf8;

SELECT user_name, sex, age FROM test
WHERE user_name LIKE 'test%' AND sex = 1 ORDER BY age;
```

**方案 A：索引 (user_name, sex, age)**

![方案 A 索引结构（一）](star-03-idx-name-sex-age-1.png)

![方案 A 索引结构（二）](star-04-idx-name-sex-age-2.png)

![方案 A 索引结构（三）](star-05-idx-name-sex-age-3.png)

- 一星 ✅：user_name 前缀匹配把范围缩窄；
- 二星 ❌：**user_name 是范围匹配**，命中多个 user_name 值，sex 只是过滤列，age 在整个命中范围内**不保证有序**——还得 filesort；
- 三星 ✅：查询列全在索引中。

**方案 B：索引 (sex, age, user_name)**

![方案 B 索引结构](star-06-idx-sex-age-name.png)

- 一星 ❌：只能等值匹配 sex，而 sex 选择性极差——索引片很宽；
- 二星 ✅：sex 等值固定后 age 有序，免排序；
- 三星 ✅：覆盖。

**两个方案都只能拿两星**：A 保"窄索引片"丢"排序"，B 保"排序"丢"窄索引片"。多数情况下两星已经能把查询范围缩得很小，**最终保哪颗星没有标准答案**——数据分布（sex 过滤后剩多少行）、结果集大小（排序代价）、查询频率，综合权衡。这正是第八节"列顺序要看实际查询"的具象化。

## 十、小结

1. **聚簇索引 = 主键 B+ 树 + 整行数据在叶子**，每表一个，没主键 MySQL 也会造一个；
2. **二级索引叶子只存 (键值, 主键)**，查整行要**回表**走两棵树；回表多时优化器宁可全表扫；
3. **联合索引一棵树、多级排序**——最左前缀的物理根源；查询列全被索引覆盖就是**覆盖索引**，免回表；
4. AHI 是 InnoDB 自建的等值查询加速小灶，人工不可干预；全文检索靠**倒排索引**，认真做搜索用 ES；
5. 建索引策略：**类型尽量小（主键尤甚）、选择性高、长字符串用前缀（选择性逼近法定长度）、只为 WHERE/JOIN/ORDER BY/GROUP BY 建、列顺序按高频查询定**；
6. **三星索引**：窄索引片（27%）+ 免排序（23%）+ 覆盖免回表（50%）；范围匹配列之后的列不再有序，三星常不可兼得，**两星可用，取舍看业务**。

至此 MySQL 基础三部曲完成：[表设计与 B+ 树底层](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)打地基，本篇把索引用起来、建对路——下一步就是执行计划与性能调优了。
