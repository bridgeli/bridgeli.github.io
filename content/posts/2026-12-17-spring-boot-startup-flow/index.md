---
title: 一张图讲透 SpringBoot 启动流程：构造器四件事、run 方法十五步与事件广播机制
author: Bridge Li
type: post
date: 2026-12-17T22:25:00+08:00
categories:
  - Spring
tags:
  - SpringBoot
  - SpringApplication
  - spring.factories
  - 事件机制
  - 启动流程
---

> **本文写给谁看**：会写 `SpringApplication.run()`，但说不清"run 之前构造器干了什么"、"spring.factories 是什么时候被读的"、"environmentPrepared 和 contextLoaded 这些事件谁发的、谁收的"的同学。
> **读完你能收获**：① 构造器四件事 + run 方法十五步的完整地图；② 理解 SpringBoot 版 SPI（spring.factories）的加载链路；③ 看懂 EventPublishingRunListener 的事件广播与监听器过滤机制；④ 与 Spring 容器 refresh() 无缝衔接。
>
> 文中配图整理自马士兵教育（mashibing.com）Spring 课程课件，流程基于 SpringBoot 2.3.x 源码；2.4+ 部分细节有重构，文末单独说明。

## 一、先看全景图

![SpringBoot 启动流程全景：构造器初始化四件事、run 方法十五步、spring.factories 加载链路与事件广播机制](spring-boot-startup-flow.png)

图很大，但结构其实清晰，分四条线：

- **左上主线**：`SpringApplication 启动 → new SpringApplication()` 构造器的四件准备工作；
- **中间主干**：`run()` 方法从第一步到第十五步的完整时序；
- **右上绿色链路**：`getSpringFactoriesInstances` 如何从 `spring.factories` 文件变成一堆实例——SpringBoot 版 SPI；
- **右下粉色链路**：监听器事件如何广播、过滤、执行——观察者模式的落地细节。

系列前篇[《一张图讲透 Spring 容器启动流程》](/posts/2026-12-17-spring-container-startup-flow/)讲的是**容器内部**的生产流水线（refresh），本篇讲的是**容器外面**那一圈：SpringBoot 如何把环境、监听器、上下文准备妥当，最后把接力棒交给 refresh。两篇拼起来才是完整的启动故事。

## 二、构造器四件事：new SpringApplication() 时就开始了

很多人以为一切从 `run()` 开始，其实 `new SpringApplication(主配置类)` 这一步已经做了四件事（图左上四个蓝框）：

| 准备工作 | 做什么 | 关键实现 |
| --- | --- | --- |
| **判断应用类型** | NONE / SERVLET / REACTIVE 三选一 | `WebApplicationType.deduceFromClasspath()`：classpath 有 `DispatcherHandler` 且没有 `DispatcherServlet` → REACTIVE；有 Servlet 相关类 → SERVLET；都没有 → NONE |
| **加载所有初始化容器** | 读 spring.factories 中的 `ApplicationContextInitializer` 实现 | `getSpringFactoriesInstances(...)` |
| **加载所有监听器** | 读 spring.factories 中的 `ApplicationListener` 实现 | 同上 |
| **找到程序运行的主类** | 推断 main 方法所在的类 | `deduceMainApplicationClass()`：new 一个异常拿栈帧，找名为 `main` 的那一帧（小技巧，值得记住） |

注意：**应用类型在这里就定死了**，它决定后面创建什么 Environment、什么 ApplicationContext。这就是为什么"引了 webflux 又引了 web 依赖"时行为会出乎意料——类型推断有自己的优先级。

## 三、右侧绿色链路：spring.factories 是怎么变成实例的

构造器里两次出现的 `getSpringFactoriesInstances`，展开就是图右上那条绿色链路：

```
根据传入的类名(key)，得到需要的工厂集合的实例
  → 记载 spring.factories 文件中的内容
  → 获取文件中对应类的全路径
  → 根据反射得到具体的实体类对象
  → 生成对应的对象之后再返回给调用者
```

这就是 **SpringBoot 版的 SPI 机制**（对比 JDK SPI 的 `ServiceLoader`）：

1. `SpringFactoriesLoader` 扫描**所有 jar** 的 `META-INF/spring.factories`，加载成 `key=接口全限定名, value=实现类列表` 的映射并缓存；
2. 按传入的 key（如 `ApplicationContextInitializer`）取出实现类全路径列表；
3. 反射实例化、按 `@Order` 排序后返回。

**关键理解：SpringBoot 的"自动"很大程度就建立在这个文件上**——starter 只要在自己的 jar 里放一份 spring.factories，声明自己的初始化器/监听器/自动配置类，主程序无需任何代码就能"发现"它们。约定优于配置的底层管道就是它。

## 四、run() 十五步主干

对照图中间的编号，把十五步按职责分成五个阶段：

### 阶段一：开场（第 1~4 步）

| 步 | 做什么 | 备注 |
| --- | --- | --- |
| 1 | **开启计时器** `StopWatch.start()` | 记录启动耗时，最后打印的 "Started xxx in N seconds" 就靠它 |
| 2 | 配置 `java.awt.headless` | 服务器无显示器/键盘场景的兜底设置，图里原话："意义不大，可以忽略" |
| 3 | **注册 listeners**：`getRunListeners(args)` 得到 `SpringApplicationRunListeners`，随即执行 `starting()` | 又是走 spring.factories 加载 `SpringApplicationRunListener`，默认只有一个实现：**EventPublishingRunListener**（图中黄色便签：它会贯穿整个启动过程，每次监听操作都从中获取具体监听器） |
| 4 | **解析命令行参数**：`new DefaultApplicationArguments(args)` | 内部用 `SimpleCommandLineArgsParser` 把 `--key=value` 解析成属性，后续会进 Environment |

注意区分两个"listener"：**SpringApplicationRunListener** 是启动流程的"里程碑播报员"（starting/environmentPrepared/…），而 **ApplicationListener** 是订阅具体事件的普通监听器。前者把里程碑包装成事件广播给后者——这就是右下粉色链路干的事，下一节展开。

### 阶段二：环境准备（第 5~7 步）

| 步 | 做什么 | 备注 |
| --- | --- | --- |
| 5 | **prepareEnvironment**：`getOrCreateEnvironment()` 按应用类型创建环境 → 配置环境（命令行参数、profiles）→ **`listeners.environmentPrepared(environment)`** | 图左侧绿框展开的就是这三小步。`application.yml/properties` 的加载就发生在这个事件里（2.3.x 由 `ConfigFileApplicationListener` 响应，2.4+ 改为 `EnvironmentPostProcessorApplicationListener` + ConfigData 机制） |
| 6 | 设置 `spring.beaninfo.ignore` | 跳过 JavaBean BeanInfo 的搜索，纯性能优化 |
| 7 | **打印 banner** | 图左侧展开：先判断有没有图片（支持 jpg/gif/png）→ 读 `banner.txt` → 都没有就循环打印默认 banner。想关就 `spring.main.banner-mode=off` |

**第 5 步是面试高频**：配置文件不是 refresh 时才读的，而是**容器还没创建、环境就绪事件广播时**就加载完了——所以监听 `ApplicationEnvironmentPreparedEvent` 能拿到全部配置，而这时一个 Bean 都还没有。

### 阶段三：上下文准备（第 8~10 步）

| 步 | 做什么 | 备注 |
| --- | --- | --- |
| 8 | **createApplicationContext**：按应用类型创建上下文 | SERVLET → `AnnotationConfigServletWebServerApplicationContext`。图左侧提醒：创建上下文时父子类构造器里做了很多初始化操作（`GenericApplicationContext` 里 new 了 `DefaultListableBeanFactory`），容易忽略 |
| 9 | 加载 `SpringBootExceptionReporter` | 启动失败时的"事故报告员"，比如端口占用时给你打印友好提示而不是裸栈 |
| 10 | **prepareContext** | 五连招，见下 |

第 10 步展开（图右下蓝绿框）：

```
applyInitializers(context)      // 构造器加载的初始化器在这里挨个执行
listeners.contextPrepared(context)
load(context, sources)          // 把主配置类注册成 BeanDefinition（图中"加载很多资源配置"）
listeners.contextLoaded(context)
```

**划重点：此时容器里只有主配置类等极少数 BeanDefinition，自动配置和组件扫描都还没发生**——那是下一步 refresh 的事。另外注意 `ApplicationContextInitializer` 的执行时机就在这（构造器加载、prepareContext 执行），这也是它和 BeanFactoryPostProcessor 的本质区别：一个在 refresh 之前摸上下文，一个在 refresh 之中改配方。

### 阶段四：核心一击（第 11 步）

| 步 | 做什么 |
| --- | --- |
| 11 | **refreshContext(context)**：调用 Spring 的 `AbstractApplicationContext#refresh()` |

图中原话："重点在 Spring 的时候讲到 refresh"。是的——组件扫描、自动配置类解析、BeanFactoryPostProcessor、BeanPostProcessor 注册、所有非懒加载单例的实例化，以及**内嵌 Tomcat 在 `onRefresh()` 中启动**，全部发生在这一步。完整拆解见[容器启动一文](/posts/2026-12-17-spring-container-startup-flow/)，此处不赘述。

**SpringBoot 启动 = 外围十四步铺垫 + refresh 一步定乾坤。**

### 阶段五：收尾（第 12~15 步）

| 步 | 做什么 | 备注 |
| --- | --- | --- |
| 12 | `afterRefresh(context, args)` | 图里原话："默认什么都不做，方便扩展"——留白也是设计 |
| 13 | `stopWatch.stop()` 并打印启动时长 | 与第 1 步呼应 |
| 14 | `listeners.started(context)` | 广播 `ApplicationStartedEvent`；随后执行 **callRunners**：`ApplicationRunner` / `CommandLineRunner`（图中未画，源码在 started 与 running 之间） |
| 15 | `listeners.running(context)` | 广播 `ApplicationReadyEvent`，应用正式就绪 |

Runner 是官方推荐的"启动后做点事"的位置（预热缓存、校验数据），比监听 ContextRefreshedEvent 更贴合 Boot 语义；如果中途任何一步抛异常，则走 `handleRunFailure`，广播 `ApplicationFailedEvent`——第 9 步的报告员就是为它准备的。

## 五、右下粉色链路：事件是怎么广播和过滤的

每次 `listeners.xxx()` 的调用，内部都是同一套动作（图右下）：

```
listeners.*()
  → EventPublishingRunListener 持有 SimpleApplicationEventMulticaster
  → initialMulticastEvent(event)          // 广播
  → 按事件类型匹配所有监听器，不符合条件的过滤掉
  → 符合条件的监听器执行自己的处理逻辑
```

图右侧黄色便签的代码就是多播器的核心循环：

```java
for (ApplicationListener<?> listener : getApplicationListeners(event, type)) {
    if (executor != null) {
        executor.execute(() -> invokeListener(listener, event)); // 有线程池 → 异步
    } else {
        invokeListener(listener, event);                          // 默认同步
    }
}
```

三个要点：

1. **按事件类型过滤**：`getApplicationListeners(event, type)` 只挑出声明关心该事件（泛型匹配 `supportsEventType`）的监听器，所以监听 `ApplicationReadyEvent` 的方法不会在 starting 阶段被误触发；
2. **默认同步**：不给多播器配 executor，监听器就在启动主线程里执行——监听器里干重活会拖慢启动，甚至阻塞就绪；
3. **事件贯穿全程**：把十五步里的事件串成时间线——

```
starting → environmentPrepared → contextPrepared → contextLoaded
        → (refresh 内部的 ContextRefreshedEvent)
        → started → ready(running)          [失败则 failed]
```

**想在哪个时机做事，就订阅哪个事件**，这与前篇"想在哪个阶段做事就用哪个扩展点"是同一设计哲学的两面：**流程分段 + 事件广播 = 框架的扩展性**。

## 六、版本注记

课件基于 **SpringBoot 2.3.x**，读新版源码时注意几处变化，主干思想不变：

- **2.4+**：run() 重构，引入 `DefaultBootstrapContext`；配置文件加载改为 ConfigData API（`EnvironmentPostProcessorApplicationListener`），`ConfigFileApplicationListener` 被移除；`SpringApplicationRunListeners` 的获取方式调整；
- **2.7 / 3.x**：自动配置类的声明从 `spring.factories` 迁移到 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，但 **Initializer / Listener 等仍走 spring.factories**；
- 事件时间线、构造器四件事、prepareContext 五连招、refresh 定乾坤这些骨架，各版本一致。

## 七、小结

1. 启动分两大段：**构造器四件事**（定类型、载初始化器、载监听器、找主类）+ **run 十五步**；
2. **spring.factories 是 SpringBoot 版 SPI**：读文件 → 取全路径 → 反射实例化 → 排序返回，starter 的"自动"由此而来；
3. **配置文件在 environmentPrepared 事件里加载**，早于容器创建；自动配置和单例实例化在 refresh 里才发生；
4. **两种 listener 别混**：RunListener 播报里程碑，ApplicationListener 订阅事件；EventPublishingRunListener 是二者之间的桥，广播默认同步、按事件类型过滤；
5. 事件时间线 `starting → environmentPrepared → contextPrepared → contextLoaded → started → ready`，失败走 `failed`；
6. 想在启动后做事：优先 `ApplicationRunner` / `CommandLineRunner`（started 与 ready 之间执行）。

至此系列四篇成环：[对象分配](/posts/2026-12-17-jvm-object-allocation-flow/)与 [Mark Word](/posts/2026-12-17-hotspot-mark-word-layout/) 讲 JVM 里对象的生与形，[Spring 容器启动](/posts/2026-12-17-spring-container-startup-flow/)讲 refresh 内部的生产线，本篇讲 refresh 外围的 Boot 铺垫——从字节到框架，一条线打通。
