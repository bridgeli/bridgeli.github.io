---
title: Java 后端面试知识体系总览：一份思维导图的修订与重构
author: Bridge Li
type: post
date: 2026-12-17T22:30:00+08:00
categories:
  - 面试
tags:
  - Java
  - 并发编程
  - Redis
  - 知识体系
---

> 本文写给谁看：准备 Java 后端面试、想快速过一遍完整知识体系的同学。
> 读完你能收获：一份按主题重组的面试知识地图——Java 基础、并发编程、JVM、Spring 全家桶、Spring Cloud、Redis、Zookeeper、Docker、MySQL 与分布式场景十大板块，每个板块给出修正后的高频考点精答；与博客已有深度文章重合的部分直接给出跳转链接，形成"总览 + 详解"的两层复习结构。

*本文整理自我 2020 年制作的一份面试复习思维导图（约 1100 个节点）。原导图是快速记录，存在不少笔误和过时结论，这次整理逐一修正并以"勘误"标注；涉及个人工作经历的分支不涉及技术通识，未收录。技术结论以 JDK 8 为基准，JDK 8 之后的变化单独标注。*

## 一、Java 基础

### 1.1 String / StringBuffer / StringBuilder

- **可变性**：String 不可变（final char[]/byte[]）；StringBuffer、StringBuilder 可变；
- **线程安全**：StringBuffer 方法加 synchronized，线程安全；StringBuilder 非线程安全，单线程首选；
- **效率**：StringBuilder > StringBuffer > String（指频繁拼接场景）。

*勘误：原导图写"StringBuffer/StringBuilder 存放在栈中，String 存放在堆中"——**错**。三者的对象实例都在堆中，栈里只有引用；String 字面量另有一份在字符串常量池（JDK 7 起常量池在堆中）。*

### 1.2 Integer 常量池

`Integer.valueOf` 对 **-128～127** 之间的值使用缓存池（IntegerCache），之外的新建对象放堆中。所以 `Integer a=127, b=127; a==b` 为 true，而 128 就是 false。上界可通过 `-XX:AutoBoxCacheMax` 调大。

### 1.3 ArrayList / LinkedList / HashMap

- ArrayList：动态数组，初始容量 0，**首次 add 才初始化为 10**，之后 1.5 倍扩容；实现了 RandomAccess 标记接口，随机访问 O(1)，中间增删要搬移元素；
- LinkedList：双向链表，无容量与扩容概念，头尾操作快，还实现了 Deque 可当双端队列；按下标访问要遍历；
- HashMap（JDK 8）：**数组 + 链表 + 红黑树**。默认容量 16、负载因子 0.75、最大容量 2^30；hash 扰动 = hashCode 高 16 位异或低 16 位；下标 = `(n-1) & hash`；容量永远是 ≥ 指定值的最小 2 的幂。

**树化条件（原导图漏了半个）**：链表长度 > 8 **且数组长度 ≥ 64** 才转红黑树；数组不足 64 时优先扩容而不树化。退化阈值是 6（留缓冲避免频繁转换）。

*勘误两处：① "红黑树又叫平衡二叉树"不准确——红黑树是**自平衡**二叉搜索树，与严格平衡的 AVL 树是两回事；② "扩容按数组的使用长度、不是总元素个数"——反了，`resize` 的判断是 **size（键值对总数）> capacity × 0.75**，与数组占用几个桶无关。*

**put 流程**（原导图截图转文字）：算 hash 定下标 → 桶空直接放 → 冲突则遍历链表/红黑树，key 已存在（hash 相同且 equals）就覆盖 value → 尾插新节点 → 链表超阈值且数组 ≥ 64 则树化 → size 超阈值则 resize 扩容为 2 倍。

**JDK 1.7 vs 1.8**：1.7 数组+链表、头插法（并发扩容可能成环）、节点叫 Entry；1.8 加红黑树、改尾插、节点叫 Node、hash 扰动简化为一次异或。

**ConcurrentHashMap**：*勘误——原导图"由 Segment 分段锁组成"只适用于 **1.7**；1.8 已改为 **CAS + synchronized 锁单个桶头节点** + 数组/链表/红黑树，锁粒度更细，size 统计用 baseCount + CounterCell 分散计数。*

### 1.4 Object 的方法

clone（protected，浅拷贝，需实现 Cloneable）、getClass（final，运行时类型）、toString（类名@十六进制 hashCode）、equals（默认比较引用，重写须连同 hashCode 一起重写）、hashCode（哈希容器定位用）、wait/notify/notifyAll（线程协作，须在 synchronized 内调用）、finalize。

*版本说明：finalize 自 JDK 9 起被废弃，JDK 18 起标记为将移除（JEP 421），资源释放请用 try-with-resources 或 Cleaner，面试别再推荐 finalize。*

## 二、并发编程（原导图最大分支）

### 2.1 三大特性与 JMM

并发编程三大问题：**原子性、可见性、有序性**（原导图写"一致性"，规范叫法是有序性）。注意与数据库 ACID（原子/一致/隔离/持久）区分，两套体系不要混。

**JMM（Java 内存模型）**：屏蔽硬件与操作系统差异的一套规范，核心是主内存与工作内存的抽象——线程对共享变量的操作在工作内存进行，何时同步回主内存由规则约束。

**重排序**：编译器与处理器为提效会重排无数据依赖的指令，单线程内遵守 as-if-serial（结果不变），多线程下就可能出问题。volatile 通过内存屏障禁止特定重排序。

### 2.2 synchronized

*勘误（原导图标题级错误）："synchronized 锁住的是当前类.class"——**不全对**。修饰实例方法锁的是 **this 实例**；修饰静态方法锁的才是 **Class 对象**；修饰代码块锁的是括号里指定的对象。锁的是堆中的对象本身（对象头 Mark Word 记录锁状态，详见[对象头一文](/posts/2026-12-17-hotspot-mark-word-layout/)），不是栈中的引用。*

- 可重入：同一线程同一把锁可反复进入（子类同步方法调父类同步方法也是重入，锁的还是同一个 this，原导图"两把锁"的解释不对）；
- 同步方法内可以调用非同步方法，非同步方法不受锁保护；
- **异常会自动释放锁**——所以同步块内要做好异常处理，避免"半更新"状态被其他线程看到；
- 不要用 String 常量、Integer 缓存对象当锁（常量池/缓存复用会导致不相干代码共享同一把锁）；
- 三大作用：互斥（原子性）、可见性（解锁前刷回主内存）、有序性。

**锁升级（JDK 6+）**：无锁 → 偏向锁（只有一个线程反复进入，Mark Word 记线程 ID）→ 轻量级锁（交替执行/轻度竞争，CAS 自旋）→ 重量级锁（竞争激烈，挂起线程走操作系统互斥量）。调用 wait() 会直接膨胀为重量级锁。偏向锁批量重偏向阈值 20 次、批量撤销 40 次。

*版本说明：偏向锁自 **JDK 15 起默认禁用并废弃**（JEP 374），新 JDK 上这套"四级锁"已简化；JDK 8 面试仍常考。自旋参数 JDK 7 起由 JVM 自适应决定，不再手工设置。*

### 2.3 volatile 与 CAS

**volatile**：保证**可见性**（写立即刷回、读失效重取，底层 lock 前缀指令 + 缓存一致性协议）与**有序性**（禁止重排序），**不保证原子性**——`i++` 用 volatile 修饰照样丢更新，这是高频陷阱。

**CAS（Compare-And-Swap）**：CPU 原子指令（x86 的 cmpxchg），比较内存值与预期值，相等才更新。Atomic 包（AtomicInteger/AtomicReference/AtomicStampedReference/数组类/字段更新器）= volatile 读 + CAS 写 + 失败自旋。

**ABA 问题**：值被改成 B 又改回 A，CAS 感知不到中间发生过变化（原导图的"耳机借还"比喻很形象）。解决：加版本号——AtomicStampedReference（版本戳）或 AtomicMarkableReference（布尔标记）。

### 2.4 锁的分类与 JUC 锁

- 显式锁（j.u.c 的 Lock 实现）vs 隐式锁（synchronized）；
- 乐观锁（CAS/版本号）vs 悲观锁（先加锁再操作）；
- 可重入（synchronized、ReentrantLock）vs 不可重入；
- 读写锁 ReentrantReadWriteLock：读读不互斥、读写/写写互斥，适合读多写少；
- **synchronized vs ReentrantLock**：后者需要手动 lock/unlock（finally 中释放），换来可中断获取锁、超时尝试、公平锁可选、多 Condition 精准唤醒。

*勘误：原导图把 LockSupport 归为"非重入锁"——LockSupport **不是锁**，是线程阻塞/唤醒原语（park/unpark），基于许可（permit）机制：unpark 可先于 park 调用（这点优于 wait/notify 的顺序约束），park 不释放已持有的锁、被中断不抛异常只置中断标志。*

**wait/sleep/park 对比**（wait vs sleep 原导图整理得很好，保留）：

| | wait | sleep | park |
| --- | --- | --- | --- |
| 所属 | Object | Thread | LockSupport |
| 释放锁 | 释放 | **不释放** | 不释放 |
| 使用位置 | 必须在 synchronized 内 | 任意 | 任意 |
| 唤醒 | notify/notifyAll/超时/中断 | 超时/中断 | unpark/中断 |
| 中断表现 | 抛 InterruptedException | 抛 InterruptedException | 不抛异常，需查中断标志 |

*勘误：原导图另一处写"sleep 和 yield 都会释放锁"——**都不释放**。sleep 让出 CPU 但不放锁，yield 提示调度器让出时间片（可能立刻又被调度），两者与锁无关。*

Condition（await/signal）配合 ReentrantLock 使用，对应 wait/notify 配合 synchronized；一把锁可建多个 Condition 实现分组精准唤醒。

**JUC 协作工具**：CountDownLatch（一次性倒数，等 N 件事完成）、CyclicBarrier（可复用的集合点，N 个线程互相等）、Semaphore（限流许可）、Exchanger（两线程交换数据）。

### 2.5 队列

**阻塞队列**（线程安全 + 阻塞式 put/take，不允许 null）：

| 队列 | 结构/边界 | 要点 |
| --- | --- | --- |
| ArrayBlockingQueue | 数组、有界 | 创建时定容；可选公平模式 |
| LinkedBlockingQueue | 链表、默认 Integer.MAX_VALUE | "无界"其实是超大界，线程池用它要当心 OOM |
| PriorityBlockingQueue | 堆、无界 | **按比较器优先级出队**，不是按插入顺序（原导图此处写反）；元素实现 Comparable 或传 Comparator |
| SynchronousQueue | 容量 0 | 每个 put 必须等一个 take 配对；不能 add，用 put（原导图笔误 pull） |
| DelayQueue | 无界 | 元素实现 Delayed 接口，到期才能取出，内部按到期时间排序 |
| LinkedBlockingDeque | 链表、双端 | 头尾都可进出 |
| LinkedTransferQueue | 链表、无界 | transfer 可直接把元素交给等待的消费者 |

**并发队列**：ConcurrentLinkedQueue/Deque，CAS 无锁实现，吞吐高于锁式阻塞队列，但没有阻塞方法。

**CopyOnWriteArrayList/Set**：写时复制整个数组，写加锁、读无锁，适合读极多写极少（如监听器列表）；代价是写开销大、读到的可能是旧快照。

### 2.6 线程池（重点）

**为什么不用 Executors 四件套**：newCachedThreadPool 最大线程 Integer.MAX_VALUE（狂建线程）；newFixedThreadPool/newSingleThreadExecutor 用无界 LinkedBlockingQueue（任务堆积 OOM）；newScheduledThreadPool 同理。**用 ThreadPoolExecutor 手动七参数**，这也是阿里规约的要求。

**七参数**：corePoolSize（核心线程数）、maximumPoolSize（最大线程数）、keepAliveTime + unit（**空闲的非核心线程**存活时间，原导图笔误写成销毁"非空闲的核心线程"）、workQueue（任务阻塞队列）、threadFactory（建线程的方式，建议自定义命名）、handler（拒绝策略）。

**任务提交顺序**（背熟）：核心线程未满 → 建核心线程执行；核心满 → 入队；队列满 → 建非核心线程直到 max；线程也满 → 拒绝策略。核心线程是懒创建的，来一个任务建一个。

**四种拒绝策略**：AbortPolicy（默认，抛 RejectedExecutionException）、DiscardPolicy（静默丢弃）、DiscardOldestPolicy（丢队头再重试提交）、CallerRunsPolicy（**调用者线程自己执行该任务**，起到反压限速作用）。

*勘误：原导图说 CallerRunsPolicy 会把多余任务"存储到另一个地方等待空余线程"——不对，没有任何暂存，就是提交任务的那个线程（比如 main）直接 run 它。*

**关闭**：shutdown（不接新任务，存量任务做完才终止）、shutdownNow（不接新任务、清空队列返回未执行任务、**对正在执行的线程发 interrupt**，能否停取决于任务响应中断）、awaitTermination（阻塞等待终止，本身不触发关闭）。

**参数怎么定**：CPU 密集型 ≈ 核数 + 1；IO 密集型 ≈ 核数 × 2 起步，理论上限 = 核数 / (1 - 阻塞系数)（阻塞系数 0.8~0.9，如 4 核阻塞 0.9 → 40）。更精细的估算：corePoolSize = 每秒任务数 × 单任务耗时；队列长度 = (corePoolSize / 单任务耗时) × 允许响应时间；max = (峰值任务数 - 队列长度) × 单任务耗时。**公式只是起点，压测定参才是终点。**

**Future**：对 Callable/Runnable 执行结果的句柄——get 阻塞取结果、cancel 取消、isDone 查状态；JDK 8 的 CompletableFuture 支持链式回调与组合，是更现代的选择。

### 2.7 AQS

AQS（AbstractQueuedSynchronizer）= **volatile int state（同步状态）+ CLH 变体的 FIFO 双向等待队列 + CAS**。ReentrantLock、Semaphore、CountDownLatch 都基于它。

- 加锁：CAS 改 state（0→1），成功则记录独占线程；失败则封装成 Node（thread、prev、next、waitStatus）入队并 park；
- 解锁：state 减到 0，唤醒队列中后继节点（前驱 waitStatus 为 SIGNAL=-1 表示"我释放后要叫醒你"）；
- 公平/非公平：非公平锁在唤醒队列头的同时允许新来的线程直接抢（可能插队成功）；公平锁先检查队列有没有前驱在等，有就老实排队。非公平吞吐更高（减少线程切换），ReentrantLock 默认非公平。

*勘误：原导图把 state 与 waitStatus 混着讲（"第一个线程状态值改为 -1"）——**state 是锁的重入计数，waitStatus 是队列节点的等待状态**（SIGNAL=-1、CANCELLED=1、CONDITION=-2、PROPAGATE=-3），两个字段两回事。另外只有一个线程持锁、无人竞争时根本不会建队列，这点原导图说对了。*

## 三、JVM

JVM 是博客已有深度文章最多的板块，这里给速答框架，细节跳转。

### 3.1 运行时数据区

![JVM 运行时数据区全景](jvm-runtime-data-areas.png)

**线程共享**：堆（对象实例与数组，GC 主战场，-Xms/-Xmx）、方法区/JDK 8 起的元空间（类元信息）；**线程私有**：虚拟机栈（栈帧 = 局部变量表 + 操作数栈 + 动态链接 + 返回地址）、本地方法栈（Native 方法，HotSpot 与虚拟机栈合一）、程序计数器（唯一不会 OOM 的区域）。

*勘误三处：① "元空间实际在磁盘内存上"——错，元空间用的是**本地内存（堆外直接内存）**，与磁盘无关；② "元空间存常量、静态变量"——JDK 7 起字符串常量池与静态变量已**移到堆中**，元空间主要是类元信息；③ 方法区回收"基本没有"——有类卸载机制，条件苛刻（实例全回收 + ClassLoader 回收 + Class 对象无引用），动态代理/字节码生成大量类时元空间也会 OOM。*

![栈、堆与 GC 的协作](jvm-stack-heap-gc.png)

堆分代：新生代（Eden : Survivor = 8:1:1）+ 老年代（约 2:1）。多线程分配内存靠 **CAS + 失败重试** 或 **TLAB**（线程本地分配缓冲）——详细流程见[对象分配一文](/posts/2026-12-17-jvm-object-allocation-flow/)。

### 3.2 类加载与双亲委派

生命周期：加载 → 链接（验证/准备/解析）→ 初始化 → 使用 → 卸载。类信息放方法区/元空间。

**双亲委派**：收到加载请求先委派父加载器，父加载不了才自己加载——防止核心类库被自定义同名类覆盖（自己写个 java.lang.String 是加载不进来的）。层级：Bootstrap（C++ 实现，加载核心库）→ Extension（JDK 9 起改名 Platform）→ Application → 自定义。

### 3.3 对象创建与访问

new 的过程：类加载检查 → 分配内存（指针碰撞/空闲列表，CAS 或 TLAB 保并发安全）→ 零值初始化 → 设置对象头（Mark Word + 类型指针）→ 执行 `<init>`。对象 = 对象头 + 实例数据 + 对齐填充。

![对象访问：栈引用 → 堆对象 → 方法区类型数据](object-access-direct-pointer.png)

访问定位两种：句柄访问（多一次间接、GC 移动对象只改句柄）与直接指针（HotSpot 采用，快一跳）。对象头 Mark Word 的位布局见[对象头详解](/posts/2026-12-17-hotspot-mark-word-layout/)。

### 3.4 GC：判活、算法、收集器

**判活**：可达性分析，从 GC Roots（栈帧局部变量、静态变量、常量引用、JNI 引用等）出发无路径可达即可回收。引用四级：强（不回收）、软（内存不足才回收，适合缓存）、弱（下次 GC 必回收）、虚（跟踪回收通知）。finalize 两次标记那套了解即可，实际已废弃（见 1.4 版本说明）。

**算法**：标记-清除（碎片）、复制（新生代，空间换效率）、标记-整理（老年代，无碎片但多一步移动）；分代收集 = 按代选算法的组合思想。

**收集器**：新生代 Serial / ParNew / Parallel Scavenge（吞吐量优先）；老年代 Serial Old / Parallel Old / CMS（最短停顿，标记-清除四阶段：初始标记→并发标记→重新标记→并发清除，缺点：占 CPU、浮动垃圾、碎片）。CMS 并发标记的漏标问题与增量更新，见[CMS 漏标一文](/posts/2026-12-17-cms-incremental-update-missed-marking/)。

*版本说明（原导图是 2020 年视角，需要更新）：JDK 8 默认 Parallel Scavenge + Parallel Old（不是 client 模式 Serial）；**JDK 9 起默认 G1**；CMS 在 JDK 14 移除；现在还有 ZGC（JDK 15 转正）与 Shenandoah 可选，"G1 最先进"的说法已过时。*

**指标**：停顿时间与吞吐量，两者权衡；并行 = 多条 GC 线程同时干活，并发 = GC 线程与应用线程同时跑。

### 3.5 代码优化 17 条（原导图整理得不错，修订后保留）

重用对象避免循环内创建；集合初始化给定容量；按访问模式选 ArrayList/LinkedList；遍历用 entrySet；大数组拷贝用 System.arraycopy；热点路径少用包装类型（自动装箱）；不要手动 System.gc()；及时置空长生命周期容器中的废弃引用；缩小变量作用域与锁粒度；ThreadLocal 缓存非线程安全对象（原导图笔误 ThreadLoader）；懒加载；少用反射；池化（连接池/线程池）；及时关资源；日志分级。

## 四、Spring / Spring Boot / SpringMVC / MyBatis

### 4.1 Spring 核心

**IOC 原理**：容器读取配置/扫描注解 → BeanDefinition 注册 → BeanFactory 实例化、依赖注入 → 初始化回调 → 放入单例池供使用。容器启动全流程见[Spring 容器启动一文](/posts/2026-12-17-spring-container-startup-flow/)。

**Bean 实例化三种方式**：构造器、静态工厂方法（factory-method）、实例工厂方法（factory-bean + factory-method）。

**属性注入**：构造器注入（**用有参构造器**，原导图写"无参构造器初始化属性"是笔误）、setter 注入、字段注入（@Autowired）。"接口注入"是上古 EJB 时代的说法，现代 Spring 不支持也不推荐。

**Bean 生命周期**（高频，按序背）：实例化 → 属性填充 → Aware 回调（BeanNameAware/BeanFactoryAware 等）→ BeanPostProcessor.**before** → @PostConstruct / InitializingBean.afterPropertiesSet / 自定义 init-method → BeanPostProcessor.**after**（AOP 代理常在这里生成）→ 使用 → @PreDestroy / DisposableBean.destroy / 自定义 destroy-method。

**BeanFactory vs ApplicationContext**：后者是前者的超集——国际化、事件发布、资源加载、环境抽象；BeanFactory 懒加载，ApplicationContext 启动时预实例化单例。

**事务管理**：声明式（@Transactional，AOP 代理实现）为主，编程式（TransactionTemplate）为辅。声明式事务失效场景（自调用、非 public、异常被吞、rollbackFor 不匹配）是比"分几种"更常考的问法。

### 4.2 Spring Boot（速答，详解见已有文章）

核心注解 @SpringBootApplication = @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan。自动装配：@EnableAutoConfiguration → @Import(AutoConfigurationImportSelector) → 读取 META-INF/spring.factories（2.7 起新增 AutoConfiguration.imports 文件）→ 按 @Conditional 条件过滤生效。完整推导见[自动装配原理](/posts/2026-12-17-spring-boot-auto-configuration/)，启动全流程见[run 方法源码分析](/posts/2026-12-17-spring-boot-run-source-analysis/)与[启动流程图](/posts/2026-12-17-spring-boot-startup-flow/)。

高频小题：bootstrap 优先于 application 加载（Spring Cloud 配置中心场景，新版本需引入 bootstrap starter）；配置文件 properties/yml 两种格式（yml 有层级、不支持 @PropertySource）；禁用特定自动配置用 `@SpringBootApplication(exclude=Xxx.class)`；按条件装配用 @Conditional 系列；启动后跑逻辑实现 ApplicationRunner/CommandLineRunner；兼容老 XML 用 @ImportResource（原导图注解名大小写笔误）。

### 4.3 SpringMVC 执行流程（一句话版 + 完整版）

一句话：请求 → DispatcherServlet → HandlerMapping 找处理器 → HandlerAdapter 执行 Controller → 返回 ModelAndView → ViewResolver 解析 → 渲染响应。

完整版把"处理器链含拦截器"、"适配器负责参数绑定与返回值处理"补上即可。前后端分离下 @ResponseBody 走 HttpMessageConverter（Jackson）直接写 JSON，不再经过视图解析——原导图"用 jackson 把对象转 JSON"说的就是这条分支。

### 4.4 MyBatis

- **#{} vs ${}**：#{} 预编译占位符（PreparedStatement 参数，防注入）；${} 字符串拼接（只能用于动态表名/列名等无法占位的场景，须自行白名单校验）；
- **缓存**：一级缓存 SqlSession 级默认开启；二级缓存 namespace 级——*勘误：原导图一处说默认关闭、另一处说默认开启，正确的是：全局 cacheEnabled 默认 true，但 mapper 不加 `<cache/>` 就不生效，所以**事实上默认不开**；值对象需可序列化*；
- **Mapper 接口原理**：JDK 动态代理，代理拦截方法后按"接口全限定名 + 方法名"定位 MappedStatement 执行 SQL——所以**方法不能重载**；
- **分页插件原理**：实现 Interceptor 拦截 Executor/StatementHandler 等四大接口之一，在拦截方法里改写 SQL 拼 limit（PageHelper 套路）；RowBounds 是内存分页，大结果集别用；
- **一对多/多对一**：collection（property + ofType 集合元素类型）/ association（property + javaType）。

## 五、Spring Cloud：老栈速答 + 新栈对照

原导图整理的是 **Netflix 全家桶时代**（2020 年前主流），面试仍会问原理，但要说得出现状：

| 组件 | 作用（原导图要点） | 现状与替代 |
| --- | --- | --- |
| Eureka | 注册中心，AP 设计；自我保护：15 分钟内 85% 实例心跳异常时不再剔除，防网络分区误杀 | 2.x 停止开发；替代 **Nacos**（AP/CP 可切） |
| Ribbon | 客户端负载均衡，IRule 七种算法（轮询/随机/权重/重试等），@LoadBalanced 生效 | 已移除；替代 **Spring Cloud LoadBalancer** |
| Feign | 声明式 HTTP 调用，封装负载均衡；@FeignClient + @EnableFeignClients | OpenFeign 仍在，底层换 LoadBalancer |
| Hystrix | 熔断降级限流，防雪崩；fallback 兜底 | 停止开发；替代 **Sentinel / Resilience4j** |
| Zuul | 网关：路由 + 过滤（鉴权/限流/日志） | 1.x 阻塞模型过时；替代 **Spring Cloud Gateway**（响应式） |
| Config + Bus | 配置中心 + 消息总线广播刷新 | 替代 **Nacos Config**（原生动态刷新） |
| Sleuth + Zipkin | 链路追踪：traceId 串调用链、spanId 标节点 | Sleuth 停更；替代 **Micrometer Tracing** + Zipkin/SkyWalking |
| Stream | 消息驱动框架，屏蔽 MQ 差异 | 仍在；不止支持 Rabbit/Kafka（原导图"只支持"过时） |

**Eureka vs Zookeeper（CAP）**：Eureka 选 AP——节点对等，注册失败可换节点重试，节点间异步复制可能短暂不一致；Zookeeper 选 CP——Leader 挂掉后选举期间（30s~120s）整个集群不可写。注册中心场景可用性通常优先于强一致，这是 Eureka/Nacos AP 模式的设计理由。

**微服务 vs 分布式**：分布式强调"部署在多台机器上协作"，微服务强调"按业务能力细粒度拆分、独立部署自治"。微服务一定是分布式，分布式不一定是微服务（原导图"分布式也是微服务的一种"说反了）。Spring Cloud 与 Dubbo 的差异核心：HTTP/REST vs RPC、全家桶 vs 服务治理内核（Dubbo 3 也已支持 Triple/gRPC 与 Mesh，边界在融合）。

Nacos 的注册链路源码级拆解见[Nacos 服务注册全链路](/posts/2026-12-17-nacos-service-registration-source/)。

## 六、Redis

### 6.1 内存淘汰策略（8 种）

内存达到 maxmemory 时：**noeviction**（默认，不淘汰，写入报错）；allkeys / volatile 两个范围 × LRU / LFU / random 三种算法 = 6 种，再加 **volatile-ttl**（剩余存活时间最短的先淘汰）。LRU 看"最近是否被用过"，LFU 看"使用频率"（4.0 引入），面试常追问两者区别与适用场景。

### 6.2 持久化

**RDB**（默认开启）：按触发条件（如 900s 内 1 次修改 / 300s 内 10 次 / 60s 内 1 万次）fork 子进程写快照，先写临时文件再原子替换，主线程不做持久化 IO；缺点是两次快照之间的数据会丢。

**AOF**：记录写命令，重启重放恢复。刷盘策略 appendfsync：always（每条，最安全最慢）/ **everysec（每秒，默认，最多丢 1 秒）** / no（交给操作系统，约 30s）。

**AOF 重写**：fork 子进程按当前内存状态生成最小命令集，期间新写入进 aof_rewrite_buf，完成后追加并替换旧文件——解决 AOF 越写越大。

*版本说明：4.0 起支持混合持久化（aof-use-rdb-preamble，重写时前半段 RDB 二进制 + 增量 AOF），兼顾恢复速度与数据安全，现在是推荐配置。*

### 6.3 主从与集群

- **全量复制**：从节点初始化，主节点 bgsave 生成 RDB 发给从节点加载；
- **增量复制**：2.8 起断线重连按复制积压缓冲区（repl_backlog）+ offset 续传，不必重头再来；
- **无盘复制**：主节点直接把 RDB 流写 socket，不落磁盘，适合磁盘慢、网络快的场景；
- **Cluster**：**16384 个哈希槽**，key 经 CRC16 后 mod 16384 定槽；每个分片主从结构，主挂从自动顶上，原主重启回来变从节点；扩容 = 新节点入集群 + 迁移槽位；
- **hash tag**：`{user1000}.order`、`{user1000}.profile` 只对花括号内内容算槽，强制相关 key 落同一节点，才能用 mset/事务/Lua 保证原子性。

### 6.4 高频场景题

- **亿级数据找固定前缀的 key**：`keys pattern` 会阻塞主线程，生产禁用；用 **SCAN 游标渐进遍历**，返回新游标接着扫，游标归 0 结束（可能重复返回，业务去重）；
- **热点 key 优化**：本地缓存（Caffeine）挡一层、key 拆多副本分摊读、读写分离扩容；
- **分布式锁**：SET key value NX EX 原子加锁 + 唯一 value 校验解锁（Lua 保证判断+删除原子性）；性能瓶颈时**分段锁**——把库存拆成 N 段各自加锁，线程各管一段，相当于把 ConcurrentHashMap 分段思想搬到 Redis；更完备的方案交给 Redisson（看门狗续期、可重入）。

## 七、Zookeeper

- **数据模型**：树形 znode，既可当目录又可存数据（默认上限 1MB）。四种类型：持久、持久顺序、**临时（会话断开自动删除）**、临时顺序——临时节点是服务探活的基础，顺序节点是分布式锁/选主的基础；
- **客户端**：原生 ZooKeeper API（异步、Watcher 一次性）、ZkClient、**Curator**（推荐，重试策略 RetryNTimes、流式 API、封装好锁与选主）；
- **监听（Curator Cache）**：NodeCache（本节点持续监听）、PathChildrenCache（子节点）、TreeCache（整棵子树）——原生 Watcher 只触发一次，要持续监听就得反复注册或用 Cache 封装；
- **ACL**：world / auth / digest（用户名密码，原导图笔误 disgest）/ ip 五种 scheme；权限 CREATE、READ、WRITE、DELETE、ADMIN（crwda）；
- **典型应用**：全局唯一 ID（顺序节点编号）、分布式锁（临时顺序节点 + 监听前一个节点，避免惊群）、注册中心（临时节点 + Watcher）、选主；
- **命令行**：zkCli.sh 连接；ls / create [-s] [-e] / get / set / delete（无子节点）/ deleteall / **stat**（原导图笔误 state）。

与 Eureka 的 CAP 取舍对比见第五节；ZK 是 CP，选举期间不可用。

## 八、Docker

- **与虚拟机比**：共享宿主机内核，无需装 Guest OS——秒级启动、资源开销小、性能接近原生、镜像分层易迁移；隔离性弱于虚拟机是代价；
- **三要素**：镜像（分层只读模板）、容器（镜像 + 可写层的运行实例）、仓库（存取镜像）；Docker 本身是容器管理引擎，不是容器；
- **流程**：启动 Docker 守护进程 → pull 镜像 → run 出容器 → 容器内跑应用；
- **端口映射**：容器网络默认与外界隔离，`-p 宿主机端口:容器端口` 才能被访问（原导图示例 `-p 8080` 少写了映射对，`-p 8080:8080` 才完整；只写一个端口是随机映射宿主机端口）；
- **常用命令勘误版**：`docker ps -a` 看容器、`docker images` 看镜像、`docker exec -it 容器 bash` 进容器（原导图笔误 Exeter）、`docker rm` 删**容器**、`docker rmi` 删**镜像**（原导图混为一谈）、pull/search/run -d；
- **同宿主机容器互访**：容器 IP 直连（重启会变，不推荐）、宿主机 IP+映射端口、**自定义 bridge 网络 + 网络别名**（官方推荐，DNS 解析别名）；
- **跨宿主机**：overlay 网络（Swarm）、flannel/Calico（K8s CNI）、或干脆上 K8s——原导图列的 Quagga 路由方案已过时，面试答 CNI 思路即可；
- 端口小注：2375 是未加密 API 端口，生产暴露必须走 2376 + TLS。

## 九、MySQL（速答框架，详解全部在系列文章里）

原导图的"MySQL 性能优化"五条（拆表/中间表/索引与 SQL 优化/缓存/主从读写分离）方向都对，但都是标题级。这块博客已有四篇深度文章，按复习顺序：

1. [表设计与 B+ 树](/posts/2026-12-17-mysql-schema-design-and-bplus-tree/)——范式、数据类型、为什么是 B+ 树；
2. [索引与三星设计](/posts/2026-12-17-mysql-index-and-three-star-design/)——聚簇/二级、覆盖索引、最左前缀、三星索引；
3. [性能调优实战](/posts/2026-12-17-mysql-performance-tuning/)——explain、慢查询、分页、锁等待；
4. [高频面试题详解](/posts/2026-12-17-mysql-interview-essentials/)——存储引擎、事务与 MVCC、日志与崩溃恢复、锁，40 题按主题重组。

面试主链一句话：ACID 靠 undo（A）+ redo（D）+ 锁与 MVCC（I）实现，C 是目的；RR 靠 Next-Key Lock 防幻读；redo 物理循环写保崩溃恢复，binlog 逻辑追加写保复制。

## 十、分布式与项目场景题

### 10.1 幂等性（原导图整理得最全的一节）

**定义**：一次执行与多次执行对系统状态的影响相同。查询天然幂等；删除指定 id 幂等；`set price=100`（绝对值更新）幂等，`price=price+100`（相对更新）不幂等。

**HTTP 语义**：GET/PUT/DELETE 幂等，POST 不幂等——这是协议约定，接口实现要自己兑现。

**产生场景**：网络重试、用户重复点击、超时补偿、MQ 重复消费——分布式系统里"恰好一次"基本靠"至少一次 + 幂等"实现。

**解决方案清单**（按层次）：前端按钮置灰/PRG 重定向（不可靠，只是体验层）；**唯一索引**防重复插入；**token + Redis**（先领号后提交，原子校验删除）；**状态机**（update ... set status='支付中' where status='待支付' and id=?，条件更新天然幂等，原导图 SQL 把 where 条件写反了）；**乐观锁版本号**（where version=old）；**防重表**（唯一键兜底）；分布式锁串行化；MQ 消费端去重表。

### 10.2 单点登录与跨域

一处登录处处登录、一处登出处处登出。核心是**认证中心 + 全局会话（token/ticket）+ 各子系统局部会话**。跨域的本质是 Cookie 不跨域名共享——解决方案：CAS 式 ticket 重定向、共享父域 Cookie（仅限同主域）、或 token 放 header 的 OAuth2/JWT 方案。

*勘误：原导图"www 为一级域名，后面的为二级域名"——域名层级从右往左数：`.com` 是顶级，`taobao.com` 是二级，`www.taobao.com` 是三级。www 只是主机名。*

### 10.3 首页高并发

- 方案一：页面静态化拆小块放 Nginx——更新只替换小块；缺点：碎片文件多、集群同步、大改版耗时；
- 方案二：**Nginx + Lua（OpenResty）从 Redis 拉数据动态渲染**——数据与模板分离，请求不进应用层，性能极高；这是"缓存前置到接入层"的思路，再往前一步就是 CDN。

### 10.4 秒杀

库存预热进 Redis → 前端限时 + 后端校验时间（防提前刷）→ 一次性 token 防重复提交 → 扣减只操作 Redis（Lua 原子扣减防超卖）→ MQ 异步落库削峰。原导图四步方向都对，补上"Lua 原子性"与"MQ 削峰"两个关键实现点才完整。

### 10.5 公钥私钥（原导图整段讲反，重写）

非对称密码学两对用途，记住口诀：**公钥加密、私钥解密；私钥签名、公钥验签**。

- **加密传输**：客户端用**服务端公钥**加密（如加密对称密钥），只有持私钥的服务端能解——公钥可公开，私钥绝不外传；
- **签名验签**：服务端用**自己的私钥**对数据摘要签名，客户端用服务端公钥验签，证明"确实是它发的、没被篡改"；
- 实践要点：RSA 常用 2048 位（1024 已不安全）；Java 侧私钥需 PKCS#8 格式（OpenSSL 默认 PKCS#1 要转换）；实际传输用"非对称交换对称密钥 + 对称加密数据"的混合方案（TLS 就是这么干的），纯 RSA 加密大数据又慢又有长度限制。

*原导图"服务器用公钥解析后与私钥比对"的流程在密码学上不成立，按上面版本重记。*

## 小结

十大板块的复习主线：

- **Java 基础**：String 三兄弟、HashMap 底层与树化双条件、ConcurrentHashMap 1.7/1.8 差异、Integer 缓存；
- **并发**：三大特性 → JMM → synchronized/volatile/CAS → 锁分类与升级 → JUC 工具 → 队列 → 线程池七参数与执行顺序 → AQS 的 state + 队列；
- **JVM**：数据区 → 类加载双亲委派 → 对象创建 → GC 判活/算法/收集器（注意 JDK 9+ 默认 G1）；
- **Spring 系**：IOC/AOP、Bean 生命周期、事务失效场景、Boot 自动装配、MVC 流程、MyBatis #{} 与动态代理；
- **Spring Cloud**：老组件讲原理 + 说得出现状与替代（Nacos/LoadBalancer/Sentinel/Gateway）；
- **Redis**：8 淘汰策略、RDB/AOF/混合持久化、16384 槽与 hash tag、SCAN、分布式锁；
- **ZK**：四类 znode、Watcher、Curator、临时顺序节点做锁；
- **Docker**：三要素、端口映射、自定义网络互访；
- **MySQL**：直接刷系列四篇；
- **场景题**：幂等方案清单、SSO、首页静态化/OpenResty、秒杀链路、公私钥口诀。

这份导图最大的价值是"体系完整"，最大的问题是"细节失准"——本次整理修正了约 30 处笔误与结论错误（synchronized 锁对象、sleep 不释放锁、元空间在本地内存、ConcurrentHashMap 1.8 结构、CallerRunsPolicy 行为、公私钥流程等），过时结论均加了版本标注。面试答题时，"机制 + 为什么 + 版本边界"三件套永远比背结论可靠。

深入阅读入口：[JVM](/posts/2026-12-17-jvm-object-allocation-flow/) · [Spring Boot](/posts/2026-12-17-spring-boot-auto-configuration/) · [Nacos](/posts/2026-12-17-nacos-service-registration-source/) · [MySQL 面试题](/posts/2026-12-17-mysql-interview-essentials/) · [ShardingSphere](/posts/2026-12-17-shardingsphere-sharding-getting-started/) · [设计模式读书笔记](/posts/2026-12-17-your-design-patterns-book-notes/)
