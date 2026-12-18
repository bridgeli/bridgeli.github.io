---
title: 一篇讲透 HotSpot 对象头 Mark Word：64 个 bit 如何同时装下 hashCode、GC 年龄和四种锁状态
author: Bridge Li
type: post
date: 2026-12-17T22:27:00+08:00
categories:
  - JVM
tags:
  - 对象头
  - Mark Word
  - synchronized
  - 锁升级
  - 偏向锁
---

> **本文写给谁看**：背过"Mark Word 里存锁状态"，但说不清"hashCode 和偏向锁的线程指针怎么共存"、"为什么年龄最大是 15"、"锁标志位 01/00/10/11 各是什么"的同学。
> **读完你能收获**：① 看懂 64 位 HotSpot 中 Mark Word 在五种状态下的完整位布局；② 理解"分时复用"这个核心设计；③ 搞懂 hashCode 与偏向锁的冲突及 JVM 的处理；④ 会用 JOL 亲手验证；⑤ 知道偏向锁在新版 JDK 中的命运。
>
> 文中配图整理自马士兵教育（mashibing.com）JVM 课程 synchronized 课件。

## 一、对象头里有什么

HotSpot 中一个普通 Java 对象在堆里的布局分三部分：

| 组成 | 64 位 JVM（开启压缩指针） | 内容 |
| --- | --- | --- |
| **Mark Word** | 8 字节（64 bit） | hashCode、GC 分代年龄、锁状态标志、线程持有的锁、偏向线程 ID、Epoch…… |
| **Klass Pointer** | 4 字节（未压缩则 8 字节） | 指向类元数据，JVM 靠它知道"你是哪个类的实例" |
| **对齐填充** | 补齐到 8 字节的倍数 | 无实际含义 |

（数组对象还多一个 4 字节的 length 字段。）

问题就出在 Mark Word 上：**只有 64 个 bit，却要存这么多东西**——hashCode 要 31 位、GC 年龄要 4 位、偏向线程指针要 54 位、锁记录指针要 62 位……加起来早就爆了。怎么装得下？

答案是：**分时复用**。这些信息的生命周期互斥——对象被偏向锁持有时不需要同时存重量级锁指针，被重量级锁持有时也不需要偏向线程 ID。于是 Mark Word 被设计成一个**随锁状态变形的联合体（union）**：同一块 64 bit，不同状态下按不同格式解释，靠最后 2 个 bit（锁标志位）+ 1 个偏向位来区分当前是哪种格式。

## 二、五种状态的位布局

先看课件原图（64 位 HotSpot，从高位到低位）：

![HotSpot Mark Word 在无锁、偏向锁、轻量级锁、重量级锁、GC 标记五种状态下的位布局](mark-word-layout.png)

整理成表（末尾 2 bit 为锁标志位）：

| 状态 | 高位内容 | 分代年龄 | 偏向位 | 锁标志位 |
| --- | --- | --- | --- | --- |
| **无锁态（new）** | 25 bit unused + **31 bit hashCode**（调用过才有）+ 1 bit unused | 4 bit | 0 | `01` |
| **偏向锁** | **54 bit 当前线程指针 JavaThread\*** + 2 bit Epoch + 1 bit unused | 4 bit | 1 | `01` |
| **轻量级锁**（自旋锁） | **62 bit 指向线程栈中 Lock Record 的指针** | — | — | `00` |
| **重量级锁** | **62 bit 指向互斥量（Monitor）的指针** | — | — | `10` |
| **GC 标记** | 62 bit CMS 过程用到的标记信息 | — | — | `11` |

几个值得注意的细节：

### 1. 无锁态和偏向锁的标志位都是 01，靠偏向位区分

`01` 只说明"没有竞争激烈的锁"，到底是纯无锁还是偏向锁，再看前面那 1 个 bit：0 = 无锁，1 = 偏向。所以判断锁状态要**两个字段连起来读**：`0 01` 无锁、`1 01` 偏向、`00` 轻量级、`10` 重量级、`11` GC 标记。

### 2. hashCode 是"如果有调用"才存在

注意图中 hashCode 后面的括号——**identity hashCode 是懒计算的**。对象刚 new 出来时那 31 bit 是空的；只有第一次调用 `Object::hashCode()`（或未被重写的 `System.identityHashCode()`）时才计算并写入。这为下面的"冲突"埋下伏笔。

### 3. 分代年龄只有 4 bit

这就是[对象分配一文](/posts/2026-12-17-jvm-object-allocation-flow/)里那个问题的答案：**4 bit 最大表示 15，所以 `MaxTenuringThreshold` 最大只能设 15**，对象在 Survivor 里每熬过一次 Young GC 年龄 +1，到顶就晋升老年代。

### 4. GC 标记态（11）与 CMS 的关系

标记位 `11` 是 GC 用的状态——对象在并发标记过程中被"借走"了 Mark Word 来存转发/标记信息。这与[《CMS 的漏标问题与 Incremental Update》](/posts/2026-12-17-cms-incremental-update-missed-marking/)讲的三色标记同属一个故事：GC 需要在对象头上做记号，而对象头寸土寸金，只能继续复用。

### 5. Epoch 是干嘛的

偏向锁里的 2 bit Epoch 是**批量重偏向/批量撤销**的代际计数。当某个类的对象偏向撤销次数达到阈值（默认 20 次触发批量重偏向，40 次批量撤销），JVM 认为"这个类的对象天生有竞争"，通过递增 class 的 epoch 让旧偏向批量失效，避免逐个撤销的开销。

## 三、最经典的矛盾：hashCode 和偏向锁不共存

对比前两行布局你会发现一个尖锐的问题：

- 无锁态：31 bit hashCode + 4 bit 年龄；
- 偏向锁：54 bit 线程指针 + 2 bit Epoch，**把 hashCode 的位置整个占掉了**。

那如果对象已经算过 hashCode，再进入偏向锁，hashCode 放哪？反过来，对象已偏向某线程，这时调用 `hashCode()` 怎么办？

HotSpot 的规则：

1. **先 hashCode，后加锁**：一旦写入过 identity hashCode，对象**永远无法进入偏向锁状态**（没地方放了），直接从轻量级锁起步；已处于偏向态的对象被调用 hashCode，偏向锁**立即撤销**，升级为轻量级锁；
2. **hashCode 搬家而不是丢失**：
   - 轻量级锁：加锁时线程会在自己的栈帧里建一个 **Lock Record**，把对象的 Mark Word 完整复制进去（官方称 **Displaced Mark Word**，置换标记字），hashCode 就保存在这份拷贝里，解锁时再写回；
   - 重量级锁：Mark Word 指向 **ObjectMonitor**，原 Mark Word（含 hashCode）保存在 monitor 内部。

这也顺带解释了轻量级锁的加锁动作本质：**CAS 地把对象 Mark Word 换成"指向自己栈中 Lock Record 的指针"**——换成功就拿到锁，hashCode、年龄等原信息都在 Displaced Mark Word 里安然无恙。

> 面试连招：「为什么调用过 hashCode 的对象不能偏向？」——因为 64 bit 装不下 54 bit 线程指针 + 31 bit hashCode，空间上互斥，只能升级锁形态把 hashCode 挪到栈/monitor 里。

## 四、顺着位布局看锁升级

Mark Word 的变形过程就是 `synchronized` 的锁升级路线：

```
无锁(0 01) → 偏向锁(1 01) → 轻量级锁(00) → 重量级锁(10)
```

- **偏向锁**：假设锁总是被同一个线程反复进入。第一次 CAS 把线程指针写进 Mark Word，之后该线程再进同步块**只需比对指针，零 CAS**；
- **轻量级锁**：出现第二个线程竞争，偏向撤销。各线程在自己栈里建 Lock Record，CAS 竞争 Mark Word；失败的线程**自旋**重试若干次，不阻塞（适应"锁持有时间很短"的场景）；
- **重量级锁**：自旋超过阈值仍拿不到（或竞争加剧），膨胀为重量级锁——Mark Word 指向 ObjectMonitor，抢不到的线程进等待队列**挂起**，让出 CPU（适应"锁竞争激烈、持有时间长"的场景）。

升级的依据是**竞争程度**，且**只升不降**（降级只发生在 STW 的特殊时机）。整套设计的动机：`synchronized` 早期直接挂起/唤醒线程（用户态↔内核态切换）太贵，JDK 6 之后按"无竞争 → 单线程重复 → 交替执行 → 激烈竞争"逐级付出恰好够用的成本。

**时代眼泪**：偏向锁的收益依赖"锁基本无竞争"的老场景，现代代码大量使用 `java.util.concurrent`，维护偏向撤销的成本反而常大于收益。**JDK 15 起偏向锁被废弃并默认关闭（JEP 374），JDK 18 彻底移除**。所以这张位布局图在新版 JDK 上，"偏向锁"一行已成为历史——但理解它依然是读懂 Mark Word 分时复用设计的最佳案例。

## 五、动手验证：JOL

不用背表，用 OpenJDK 的 JOL（Java Object Layout）直接打印对象头：

```xml
<dependency>
    <groupId>org.openjdk.jol</groupId>
    <artifactId>jol-core</artifactId>
    <version>0.17</version>
</dependency>
```

```java
import org.openjdk.jol.info.ClassLayout;

public class MarkWordDemo {
    public static void main(String[] args) throws InterruptedException {
        // JDK 8/11 想观察偏向锁需 -XX:BiasedLockingStartupDelay=0
        Object o = new Object();
        System.out.println(ClassLayout.parseInstance(o).toPrintable()); // 无锁

        System.out.println(o.hashCode());
        System.out.println(ClassLayout.parseInstance(o).toPrintable()); // hashCode 已写入

        synchronized (o) {
            System.out.println(ClassLayout.parseInstance(o).toPrintable()); // 轻量级锁
        }
    }
}
```

观察输出中最后几个 bit：无锁 `001`（偏向位 0 + 标志 01）、加锁后 `00`，与表格逐位对得上。再试试"先 synchronized 再 hashCode"、两个线程交替/同时抢锁，就能亲眼看到偏向、轻量级、重量级三种形态。

## 六、小结

1. Mark Word 是**分时复用的 64 bit**：锁标志位（2 bit）+ 偏向位（1 bit）决定当前按哪种格式解读；
2. 五种格式：无锁（hashCode + 年龄）、偏向（线程指针 + Epoch + 年龄）、轻量级（Lock Record 指针）、重量级（Monitor 指针）、GC 标记；
3. **hashCode 与偏向锁空间互斥**：算过 hashCode 就不能偏向；hashCode 靠 Displaced Mark Word / Monitor 保存，不会丢；
4. **年龄 4 bit → 晋升阈值上限 15**；GC 标记态 `11` 服务于 CMS 等并发标记；
5. 锁升级 = Mark Word 的变形记：偏向（零 CAS）→ 轻量级（CAS + 自旋）→ 重量级（挂起），按竞争程度逐级加价，只升不降；
6. 偏向锁自 JDK 15 默认关闭、JDK 18 移除，读老资料和老面试题时注意 JDK 版本背景。

至此这个系列三篇连成一条线：[对象分配](/posts/2026-12-17-jvm-object-allocation-flow/)讲对象**生在哪儿、何时挪**，本篇讲对象头里**记了什么、锁怎么变**，[CMS 漏标](/posts/2026-12-17-cms-incremental-update-missed-marking/)讲 GC **如何不误杀活对象**——对象的一生，齐了。
