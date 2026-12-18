---
title: ShardingSphere 实战（一）：分库分表原理与 Sharding-JDBC 垂直分库实战
author: Bridge Li
type: post
date: 2026-12-17T22:17:00+08:00
categories:
  - MySQL
tags:
  - ShardingSphere
  - 分库分表
  - Sharding-JDBC
  - 读写分离
---

> 本文写给谁看：数据库单表数据量越来越大、读写分离和缓存都扛不住，准备上分库分表的后端同学。
> 读完你能收获：理解架构从单体到分库分表的演进路径、四种拆分方式与切分规则、分库分表带来的五大问题；搞懂 ShardingSphere 三种形态的选型、Sharding-JDBC 的核心概念（逻辑表/绑定表/广播表、分片算法与策略、分布式主键）；并动手用 Spring Boot + Sharding-JDBC 完成一个垂直分库的完整 Demo。

*本文根据马士兵教育（mashibing.com）《Apache ShardingSphere 实战与核心源码剖析》第一节课程笔记整理，示例环境为课程当时的 Spring Boot 2.3.7 + ShardingSphere-JDBC 5.1.1 + MySQL 5.7，涉及新旧版本差异的地方均有标注。*

前置阅读：分库分表是单机优化手段用尽之后的选择，建议先看完 MySQL 系列前三篇——[表设计与 B+ 树](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)、[索引与三星设计](/posts/2026-12-17-mysql-index-and-three-star-design/)、[性能调优实战](/posts/2026-12-17-mysql-performance-tuning/)，再来看本篇。

## 一、为什么要分库分表：架构演进之路

随着互联网的发展，数据量级从 GB 到 TB 再到 PB 指数增长，传统单体关系型数据库已经无法满足快速查询与写入的需求。阿里、百度、腾讯这样的巨头，数据量据说已接近 EB 级：

![阿里数据中心内景](alibaba-data-center.jpg)

有人会问：为什么不用 NoSQL？一个重要原因是 **NoSQL 对事务的支持不完善**，在涉及资金的交易类业务里，MySQL 这类关系型数据库仍不可替代。

典型的问题有三个：**用户请求量大、单库数据量过大、单表数据量过大**。解决路径整体上是：单机数据库 → 主从架构 → 分库分表。下面用一个理财平台的版本演进来看这个过程。

### 1.1 V1.0：单体应用 + 单库单表

项目早期是一个单体应用（一个 JAR/WAR 归档包包含所有功能）：

![单体应用架构](monolithic-architecture.jpg)

User 表、Order 表等所有表都在同一个数据库中。用户量少、访问量少时，单库单表没有问题。但机器都是单台，随着业务规模增长，瓶颈和隐患会逐渐暴露。

### 1.2 V1.x：应用服务器集群化

访问量继续增加，单台应用服务器扛不住了，于是把应用服务器集群化：

![应用服务器集群](app-cluster-architecture.jpg)

新问题随之而来：应用层的性能拉上来了，但所有压力都集中到了数据库这一层：

![数据库成为瓶颈](db-bottleneck.jpg)

### 1.3 V2.0：主从复制 + 读写分离

如何提高数据库层的性能？首选 **主从复制、读写分离**：

![主从复制读写分离](master-slave-read-write-split.jpg)

一个经验数据：写 10000 条耗时约 3 分钟，读 10000 条只要 5 秒；而整体操作中读占八成、写占两成。把占大头的读流量分摊到多个从库上，收益非常明显。

注意：**读写分离的各数据节点中，数据内容是一致的**（每个节点都是全量数据）：

![读写分离节点数据一致](read-write-split-data-consistency.jpg)

### 1.4 V2.x：再加缓存

秒杀、抢购这类热点数据没必要每次都打到数据库，于是引入 Redis、Memcache 做缓存层：

![读写分离加缓存](read-write-split-with-cache.png)

但缓存也有极限：

1. 缓存只能缓解**读**压力，数据库的**写**压力依然很大；
2. 数据量继续增大，单表查询性能还是会持续劣化（B+ 树层数变高、索引维护成本变大）。

走到这一步，所有数据仍然在同一个数据库中。缓存、主从、读写分离都用尽了，数据库仍是最大瓶颈——这时就轮到**垂直拆分和水平拆分**登场了。

## 二、分库分表的四种方式

### 2.1 什么是分库分表

简单说，就是按某种特定条件，把原本存放在同一个数据库中的数据分散到多个数据库（主机）上，以分摊单台设备的负载：

![分库分表总览](sharding-overview.jpg)

两个值得先想清楚的问题：分库分表到底解决了什么问题？什么情况下才需要分库分表？——它是"最后的手段"，不是银弹，单表几百万行、索引设计合理时往往还远没到需要拆分的地步。

### 2.2 垂直分库：按业务拆库

数据库中不同的表对应不同的业务，垂直分库就是**按业务把表分类，分布到不同的数据库上**，并把数据库部署在不同服务器上，多台服务器共同分摊压力：

![垂直分库](vertical-database-split.jpg)

- 优点：解决业务层面的耦合，业务清晰；不同业务的数据可以分级管理、维护、监控、扩展；高并发场景下能一定程度提高访问性能。
- 局限：**没有解决单表数据量过大的问题**——订单表还是那张订单表。

### 2.3 垂直分表：按字段拆表

表中字段太多、且包含大字段（TEXT/BLOB）时，查询的 IO 和内存都会受影响；更新数据时产生的 binlog 也很大，主从同步压力随之增大。垂直分表就是**把一张字段很多的表按字段拆成多张表**，每张表存一部分字段：

![垂直分表](vertical-table-split.jpg)

常见做法是"冷热分离"：高频访问的短字段放主表，低频的大字段放扩展表，用主键关联。这与[表设计篇](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)中"大字段单独建表"的建议一脉相承。

### 2.4 水平分库：按行拆到不同库

把同一张表的数据按某种规则切分到**多个数据库（主机）**上，每个库都有这张表，只是数据集合不同。例如订单表按 id 奇偶分别存到不同库：

![水平分库](horizontal-database-split.jpg)

水平分库能有效缓解单机单库的性能瓶颈，突破 IO、连接数、硬件资源的限制。

### 2.5 水平分表：按行拆到同库多表

针对数据量巨大的单张表（比如订单表），按规则把数据切分到**同一个库的多张表**里：

![水平分表](horizontal-table-split.jpg)

注意：表还在同一个库中，**库级别的 IO 瓶颈依然存在**，它解决的是单表过大导致的查询/维护劣化。

四种方式一句话总结：

- **垂直分表**：一张表按**字段**拆成多表，每表存部分字段；
- **垂直分库**：按**业务**把表分到不同库，库部署在不同服务器；
- **水平分库**：一张表的**数据行**按规则分到**不同数据库**，每库只有部分数据；
- **水平分表**：一张表的**数据行**按规则分到**同库的多张表**，每表只有部分数据。

### 2.6 切分规则怎么选

**水平分库的原则**：不跨库、不跨表，保证同一类数据落在同一台服务器上；切分前要考虑数据获取效率——如果每次查询都要跨多个节点，就要谨慎选择切分键。

**水平分表常见规则**：

- **RANGE（范围）**：按时间（年/月/日）、按地域（省/市）、按大小（如每 100 万行一张表）；
- **HASH（哈希）**：如用户 ID 取模。

不同业务适合的规则不同：

- **用户表**：范围法（1~1000 万一张表、1000 万~2000 万一张表）实现简单，但新数据集中写入最新一张表，会出现单表负载偏高；按用户 ID HASH 则能让数据尽量均衡分布。
- **流水表**：天然带时间属性，按每天新增流水量决定按年、按月还是按日分库分表，也方便历史数据归档。

### 2.7 分库分表带来的五大问题

拆分不是免费的午餐，会引入一批新问题：

1. **事务一致性**：更新内容分布在不同库时，本地事务管不住了，需要分布式事务方案（ShardingSphere 提供 XA 与 BASE 柔性事务，见后文）。
2. **跨节点关联查询**：原本一个库里的 join，拆分后无法直接执行，需要在代码层拆开查询再拼装结果（或通过绑定表/广播表规避，见第四节）。
3. **分页排序**：每个库返回的结果集各自有序，全局需要把多库数据汇总后在内存中归并排序，深分页时非常消耗资源。
4. **主键避重**：各库各表独立自增必然撞号，需要全局唯一主键（雪花算法等，见 4.4）。
5. **公共表**：字典表等公共数据每个库都要用，一处更新需要同步到所有库（广播表机制）。

带着这些问题，我们来认识 Apache ShardingSphere——它就是为了解决这些问题而生的。

## 三、初识 ShardingSphere

### 3.1 Database Plus 设计哲学

Apache ShardingSphere 是一款分布式数据库生态系统，可以把任意数据库转换为分布式数据库，并通过数据分片、弹性伸缩、加密等能力对原有数据库进行增强。官网：<https://shardingsphere.apache.org/document/current/cn/overview/>

![ShardingSphere 生态](shardingsphere-ecosystem.jpg)

它的设计哲学是 **Database Plus**：构建异构数据库上层的标准和生态，充分合理地利用现有数据库的计算和存储能力，而**不是实现一个全新的数据库**。它站在数据库的上层视角，关注数据库之间的协作多于数据库自身：

![Database Plus 理念](database-plus-philosophy.jpg)

### 3.2 三种产品形态

ShardingSphere 由三款相互独立的产品组成，均提供标准化的数据分片、分布式事务和数据库治理功能：

![三种产品形态](three-products.jpg)

- **Sharding-JDBC**：轻量级 Java 框架，在 JDBC 层提供额外服务，以 jar 包形式使用，可理解为"增强版 JDBC 驱动"；
- **Sharding-Proxy**：独立部署的透明化数据库代理端，对应用完全透明，可直接当作 MySQL/PostgreSQL 使用；
- **Sharding-Sidecar**：定位为 Kubernetes 的云原生数据库代理（Sidecar 模式）。*勘误：原讲义标注"规划中"，该项目后来并未落地，已从官方路线图中移除，了解概念即可。*

三者也可以混合部署（JDBC + Proxy 混合架构），兼顾性能与统一运维入口：

![混合架构](jdbc-proxy-hybrid.jpg)

### 3.3 Sharding-JDBC vs Sharding-Proxy 怎么选

| 对比项 | Sharding-JDBC | Sharding-Proxy |
| --- | --- | --- |
| 数据库 | 任意（实现 JDBC 规范即可） | MySQL/PostgreSQL |
| 连接消耗数 | 高 | 低 |
| 异构语言 | 仅 Java | 任意 |
| 性能 | 损耗低（客户端直连） | 损耗略高（多一跳代理） |
| 无中心化 | 是 | 否 |
| 静态入口 | 无 | 有（对 DBA 友好） |

理解两者差异的关键：

- **Sharding-JDBC 是客户端工具包**，分片规则以配置/jar 包形式随应用部署，应用需要引入依赖并维护分片配置（原讲义说"对业务侵入大"，更准确的说法是：**SQL 层面无侵入，但部署与配置层面有侵入**——分片规则的升级要跟着应用发版走）。优点是直连数据库、性能损耗低、支持的数据库多。
- **Sharding-Proxy 是独立服务**，对应用零侵入，像用一个普通 MySQL 一样使用它，屏蔽了底层分库分表的复杂度，运维和开发只面向 Proxy 操作；代价是多一层网络跳转，且只支持 MySQL/PostgreSQL 协议。

选型经验：**Java 技术栈、追求性能 → Sharding-JDBC；异构语言、需要给 DBA 统一入口、希望规则集中管理 → Sharding-Proxy**。

![ShardingSphere 项目状态](project-status.jpg)

## 四、Sharding-JDBC 核心概念

Sharding-JDBC 使用客户端直连数据库，无需额外部署，完全兼容 JDBC 和各种 ORM 框架：

- 适用于任何基于 Java 的 ORM 框架：JPA、Hibernate、MyBatis、Spring JDBC Template 或直接 JDBC；
- 兼容任何第三方连接池：DBCP、C3P0、Druid、HikariCP 等；
- 支持任意实现 JDBC 规范的数据库：MySQL、Oracle、SQLServer、PostgreSQL 等。

![Sharding-JDBC 架构](sharding-jdbc-architecture.jpg)

主要功能三大块：**数据分片**（分库分表、读写分离、分片策略、分布式主键）、**分布式事务**（标准化事务接口、XA 强一致性事务、BASE 柔性事务）、**数据库治理**（配置动态化、编排治理、数据脱敏、链路追踪）。

![Sharding-JDBC 内部结构](sharding-jdbc-internals.jpg)

*版本说明：上图是 4.x 时代的内部结构（黄色入口 API 如 ShardingDataSourceFactory / MasterSlaveDataSourceFactory，蓝色配置对象如 ShardingRuleConfiguration）。5.x 起这些工厂类与 Java 配置 API 已被移除，统一改为 YAML / properties 配置 + 标准 DataSource（5.3.0 起进一步改为 ShardingSphere JDBC Driver 方式）。概念分层仍然成立：入口 → 规则配置 → 内部规则对象 → 实现 DataSource 接口的 ShardingSphereDataSource。本文实战部分使用的就是 5.1.1 的 properties 配置方式。*

### 4.1 表相关概念

垂直拆分一般在数据库设计初期就完成（与业务直接相关），而"分库分表"通常指**水平拆分**：把一张大表 t_order 拆成结构完全一致的 t_order_0 … t_order_9，每张表只存部分数据。

![分片核心概念](sharding-core-concepts.jpg)

- **逻辑表**：水平拆分后结构相同的一类表的总称。t_order 拆成 t_order_0…t_order_9 后，物理上已不存在 t_order，它就是逻辑表——**应用 SQL 里写的都是逻辑表名**。
- **真实表**：数据库中真实存在的物理表，即 t_order_0…t_order_9。
- **数据节点**：分片后的最小单元，由"数据源 + 表"组成，如 `t_order_db1.t_order_0`。

### 4.2 绑定表：避免笛卡尔积关联

**绑定表**指分片规则一致的主子表。例如 t_order 和 t_order_item 都按 order_id 分片，则互为绑定表。

不配置绑定关系时，关联查询会产生笛卡尔积路由。假设各拆成 2 张表：

```sql
select * from t_order o join t_order_item i on o.order_id = i.order_id
where o.order_id in (10, 11);
```

会被路由成 2 × 2 = 4 条 SQL：

```sql
select * from t_order0 o join t_order_item0 i on o.order_id=i.order_id where o.order_id in (10,11);
select * from t_order0 o join t_order_item1 i on o.order_id=i.order_id where o.order_id in (10,11);
select * from t_order1 o join t_order_item0 i on o.order_id=i.order_id where o.order_id in (10,11);
select * from t_order1 o join t_order_item1 i on o.order_id=i.order_id where o.order_id in (10,11);
```

![未配置绑定表的笛卡尔积路由](cartesian-product-join.jpg)

配置绑定表关系后，分片规则一致的数据必然落在同一下标的表中，只需 t_order_0 join t_order_item_0、t_order_1 join t_order_item_1，路由从 4 条降为 2 条：

![绑定表关联路由](binding-table-join.jpg)

### 4.3 广播表与单表

- **广播表**：字典表、省份信息等没必要分片的表，在**所有数据节点上存储完全相同的表结构和数据**，方便与海量数据表就近关联；更新时由 ShardingSphere 同步写入所有节点，解决 2.7 中的"公共表"问题。
- **单表**：所有分片数据源中只存在唯一一张的表，适用于数据量不大且不需要分片的场景。

### 4.4 分片算法与分片策略

分片算法与业务紧密相关，ShardingSphere 不内置具体业务算法，而是抽象出接口让开发者实现。4.x 提供 4 种**分片算法**：

- **精确分片算法**：处理单分片键的 `=` 与 `IN`；
- **范围分片算法**：处理单分片键的 `BETWEEN AND`、`>`、`<`、`>=`、`<=`；
- **复合分片算法**：处理多分片键场景，键之间的逻辑由开发者自行处理；
- **Hint 分片算法**：分片值不由 SQL 决定而由外部条件决定时使用（如内部系统按员工登录主键分库，但表中并无此字段），通过 Java API 或 SQL 注释注入。

**分片策略 = 分片键 + 分片算法**，4.x 提供 5 种：

| 策略 | 分片键 | 说明 |
| --- | --- | --- |
| StandardShardingStrategy 标准 | 单键 | 精确算法必选、范围算法可选；SQL 用了范围查询却没配范围算法时，会**全库路由扫描**，效率低 |
| ComplexShardingStrategy 复合 | 多键 | 键值组合与操作符透传给算法，完全由开发者实现，灵活度最高 |
| InlineShardingStrategy 行表达式 | 单键 | Groovy 表达式，如 `t_user_$->{u_id % 8}` 表示按 u_id 模 8 分成 8 张表，免写 Java 代码 |
| HintShardingStrategy | 无（Hint 指定） | 通过 Hint 注入分片值而非从 SQL 提取 |
| NoneShardingStrategy 不分片 | 无 | 不分片 |

*版本说明：以上是 4.x 的 API 划分。5.x 把"策略"合并进了"分片算法"配置（`sharding-algorithms`），内置了 MOD、HASH_MOD、INLINE、VOLUME_RANGE、BOUNDARY_RANGE、AUTO_INTERVAL 等现成算法，简单取模场景不再需要写代码；自定义逻辑通过 CLASS_BASED 类型对接 STANDARD/COMPLEX/HINT 三种 SPI 接口。理解时抓住"精确/范围/复合/Hint"这四类场景即可，新旧版本一一对应。*

### 4.5 分布式主键

分片后，同一逻辑表的不同真实表各自自增，无法互相感知，必然产生重复主键。

> 可以用"设置自增初始值 + 步长"错开各表 ID，但后期增加分片要逐一修改步长，运维成本高、缺乏扩展性，**不建议**。

ShardingSphere 内置两种主键生成器，也开放接口自定义：

- **UUID**：`UUID.randomUUID()`，简单但无序、字符串长，作为 InnoDB 主键会导致页分裂（原因见[B+ 树篇](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)），不推荐做主键；
- **SNOWFLAKE（默认）**：雪花算法生成 64 bit 长整型，趋势递增、含时间戳 + 工作机器 ID + 序列号，是分片场景的主流选择。

## 五、实战：Spring Boot + Sharding-JDBC 实现垂直分库

第一个 Demo 先做最简单的**垂直分库**：订单库和用户库分别在两台 MySQL 上，应用只配一个逻辑数据源，由 Sharding-JDBC 按表路由到对应的库。

### 5.1 环境与建库建表

环境要求：JDK 1.8+，MySQL 推荐 5.7（课程环境），准备两台 MySQL：

```text
mysql-server1  192.168.52.10   -> 订单库 msb_payorder_db
mysql-server2  192.168.52.11   -> 用户库 msb_user_db
```

![Demo 库表布局](demo-database-layout.jpg)

server1 上创建订单库和 pay_order 表：

```sql
CREATE DATABASE msb_payorder_db CHARACTER SET 'utf8mb4';

CREATE TABLE `pay_order` (
  `order_id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) DEFAULT NULL,
  `product_name` varchar(128) DEFAULT NULL,
  `COUNT` int(11) DEFAULT NULL,
  PRIMARY KEY (`order_id`)
) ENGINE=InnoDB AUTO_INCREMENT=12345679 DEFAULT CHARSET=utf8mb4;
```

server2 上创建用户库和 users 表：

```sql
CREATE DATABASE msb_user_db CHARACTER SET 'utf8mb4';

CREATE TABLE `users` (
  `id` int(11) NOT NULL,
  `username` varchar(255) NOT NULL COMMENT '用户昵称',
  `phone` varchar(255) NOT NULL COMMENT '注册手机',
  `PASSWORD` varchar(255) DEFAULT NULL COMMENT '用户密码',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

*勘误两处：① 原讲义字符集用 utf8，MySQL 的 utf8 实为 utf8mb3（最多 3 字节，存不了 emoji），建议一律 utf8mb4；② `COUNT` 是聚合函数名、`PASSWORD` 在 5.7 是函数名（8.0 已移除该函数），作列名必须像上面这样加反引号，实际项目中建议直接改名为 `quantity`、`password_hash` 之类，避免踩坑。*

### 5.2 创建 Spring Boot 工程

环境组合：`Spring Boot 2.3.7` + `MyBatis-Plus` + `ShardingSphere-JDBC 5.1.1` + `HikariCP` + `MySQL 5.7`。可用 Spring 脚手架（<https://start.aliyun.com> 或 start.spring.io）生成工程：

![脚手架创建工程](spring-initializr.jpg)

核心依赖（pom.xml 节选）：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency>
    <groupId>org.apache.shardingsphere</groupId>
    <artifactId>shardingsphere-jdbc-core-spring-boot-starter</artifactId>
    <version>5.1.1</version>
</dependency>

<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.3.1</version>
</dependency>

<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <scope>runtime</scope>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

*版本说明：`shardingsphere-jdbc-core-spring-boot-starter` 只存在于 5.0～5.2.x；5.3.0 起官方移除了 Spring Boot Starter 与 Spring Namespace，改用 ShardingSphere JDBC Driver（`jdbc:shardingsphere:classpath:xxx.yaml`）接入，新项目请按新方式配置。本文按课程版本 5.1.1 演示。*

### 5.3 实体类与 Mapper

实体类上的 `@TableName` 写的是**逻辑表名**——应用完全感知不到底层拆分：

```java
@TableName("pay_order") // 逻辑表名
@Data
@ToString
public class PayOrder {
    @TableId
    private long order_id;
    private long user_id;
    private String product_name;
    private int count;
}

@TableName("users")
@Data
@ToString
public class User {
    @TableId
    private long id;
    private String username;
    private String phone;
    private String password;
}
```

Mapper 直接继承 MyBatis-Plus 的 BaseMapper，零 SQL：

```java
@Mapper
public interface PayOrderMapper extends BaseMapper<PayOrder> {
}

@Mapper
public interface UserMapper extends BaseMapper<User> {
}
```

### 5.4 配置：数据源 + 数据节点

application.properties 是垂直分库的核心，共三段。

**① 定义两个真实数据源**（Hikari 连接池）：

```properties
spring.application.name=sharding-jdbc

spring.shardingsphere.datasource.names=db1,db2

# 数据源1：订单库
spring.shardingsphere.datasource.db1.type=com.zaxxer.hikari.HikariDataSource
spring.shardingsphere.datasource.db1.driver-class-name=com.mysql.cj.jdbc.Driver
spring.shardingsphere.datasource.db1.url=jdbc:mysql://192.168.52.10:3306/msb_payorder_db?characterEncoding=UTF-8&useSSL=false
spring.shardingsphere.datasource.db1.username=root
spring.shardingsphere.datasource.db1.password=your_password

# 数据源2：用户库
spring.shardingsphere.datasource.db2.type=com.zaxxer.hikari.HikariDataSource
spring.shardingsphere.datasource.db2.driver-class-name=com.mysql.cj.jdbc.Driver
spring.shardingsphere.datasource.db2.url=jdbc:mysql://192.168.52.11:3306/msb_user_db?characterEncoding=UTF-8&useSSL=false
spring.shardingsphere.datasource.db2.username=root
spring.shardingsphere.datasource.db2.password=your_password
```

*勘误：原讲义驱动写的是 `com.mysql.jdbc.Driver`，这是 Connector/J 5.x 的旧类名，8.x 起应为 `com.mysql.cj.jdbc.Driver`（旧类名仍可用但会打警告）。另外示例密码已替换为占位符，真实密码不要提交到代码库。*

**② 配置数据节点**：告诉 ShardingSphere 每张逻辑表落在哪个库——这就是"垂直分库规则"本身：

```properties
# 由数据源名 + 表名组成，以小数点分隔；多个表逗号分隔，支持 inline 表达式
spring.shardingsphere.rules.sharding.tables.pay_order.actual-data-nodes=db1.pay_order
spring.shardingsphere.rules.sharding.tables.users.actual-data-nodes=db2.users
```

**③ 打开 SQL 日志**，方便观察路由结果：

```properties
mybatis-plus.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

### 5.5 测试：一次插入，两个库各得其所

```java
@SpringBootTest
class ShardingJdbcApplicationTests {

    @Autowired
    private UserMapper userMapper;

    @Autowired
    private PayOrderMapper payOrderMapper;

    @Test
    public void testInsert() {
        User user = new User();
        user.setId(1003L);
        user.setUsername("猕猴桃");
        user.setPhone("15612344321");
        user.setPassword("123456");
        userMapper.insert(user);

        PayOrder payOrder = new PayOrder();
        payOrder.setOrder_id(2001L);
        payOrder.setProduct_name("电视");
        payOrder.setUser_id(user.getId());
        payOrderMapper.insert(payOrder);
    }

    @Test
    public void testSelect() {
        User user = userMapper.selectById(1003L);
        System.out.println(user);
    }
}
```

运行后从 ShardingSphere 的 SQL 日志可以看到：`users` 的插入/查询被路由到 **db2（192.168.52.11 用户库）**，`pay_order` 被路由到 **db1（192.168.52.10 订单库）**。应用代码里只有一个数据源、写的是逻辑表名，跨库路由完全由 Sharding-JDBC 完成——这就是垂直分库对业务的"透明"。

注意此时两库之间**无法 join、无跨库事务**：`testInsert` 里两次插入并不在一个原子事务里（默认 LOCAL 事务只保证单库），这正是 2.7 提到的问题，后续章节的分布式事务会解决它。

## 六、新旧版本差异速查

课程横跨 4.x 概念图与 5.1 实战，容易混淆，集中对照一下：

| 主题 | 4.x（讲义概念部分） | 5.1.x（本文实战） | 5.3+（当前主流） |
| --- | --- | --- | --- |
| 接入方式 | Java API / YAML / Spring Namespace | properties / YAML + Spring Boot Starter | JDBC Driver（`jdbc:shardingsphere:`），Starter 已移除 |
| 入口工厂 | ShardingDataSourceFactory 等 | 自动装配 ShardingSphereDataSource | DriverManager 标准加载 |
| 分片配置 | 5 种 ShardingStrategy | sharding-algorithms（MOD/INLINE 等内置） | 同 5.1，算法持续增强 |
| 读写分离 | MasterSlaveRuleConfiguration | readwrite-splitting 规则 | 同左（术语已全面改为 readwrite-splitting） |
| Sidecar | 规划中 | 未落地 | 已从路线图移除 |

学习建议：概念（逻辑表、绑定表、广播表、分片键与算法、分布式主键）是跨版本通用的，先把概念吃透；动手时以你实际使用的版本官方文档为准。

## 小结

- 架构演进：单体单库 → 应用集群 → 主从读写分离 → 加缓存 → **分库分表**；每一步都是被上一步的瓶颈逼出来的，分库分表是最后的手段；
- 四种拆分：垂直分库（按业务）、垂直分表（按字段）、水平分库（按行到多库）、水平分表（按行到同库多表）；切分规则 RANGE / HASH，选键原则是"不跨库不跨表"；
- 五大问题：分布式事务、跨节点 join、分页排序归并、全局主键、公共表——分别对应 XA/BASE 事务、绑定表、内存归并、雪花算法、广播表；
- ShardingSphere 三形态：Java 栈选 Sharding-JDBC（直连、损耗低），异构语言/统一运维选 Sharding-Proxy（零侵入、多一跳）；
- 核心概念：SQL 写逻辑表，路由到真实表；绑定表消笛卡尔积；分片策略 = 分片键 + 分片算法；
- 实战：两个数据源 + 两行 actual-data-nodes 配置即可完成垂直分库，业务代码零改动。

本节只做了垂直分库热身，水平分库分表、读写分离、绑定表/广播表实战与内核源码剖析将在后续笔记中展开。单机层面的优化功课请先补齐：[表设计与 B+ 树](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)、[索引与三星设计](/posts/2026-12-17-mysql-index-and-three-star-design/)、[性能调优实战](/posts/2026-12-17-mysql-performance-tuning/)。
