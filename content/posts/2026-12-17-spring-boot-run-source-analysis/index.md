---
title: SpringBoot 源码实战：自动装配为什么不走 selectImports？DeferredImportSelector、源码环境搭建与 run 方法逐行读
author: Bridge Li
type: post
date: 2026-12-17T22:23:00+08:00
categories:
  - Spring
tags:
  - SpringBoot
  - DeferredImportSelector
  - 源码分析
  - SpringApplication
  - 源码环境
---

> **本文写给谁看**：看过自动装配的原理图，兴冲冲打断点想验证，却发现"咦，怎么没进 `selectImports` 方法"的同学；以及想搭一套能写注释的 SpringBoot 源码环境的同学。
> **读完你能收获**：① 解开"断点不进 selectImports"之谜，彻底搞懂 ImportSelector 与 DeferredImportSelector 的时机差异；② 明白自动配置为什么必须"最后导入"；③ 搭好本地源码环境；④ 源码级过一遍 run 方法与构造器四件事的实现细节。
>
> 本文整理自马士兵教育（mashibing.com）Spring 课程笔记，源码基于 **SpringBoot 2.2.5.RELEASE**。本篇是[《一张图讲透 SpringBoot 启动流程》](/posts/2026-12-17-spring-boot-startup-flow/)的源码姊妹篇：那篇看地图，这篇下矿井。

## 一、一个"翻车"现场：断点为什么不进 selectImports

[自动装配一文](/posts/2026-12-17-spring-boot-auto-configuration/)讲过：`@EnableAutoConfiguration` 通过 `@Import` 导入了 `AutoConfigurationImportSelector`，它实现了 `ImportSelector` 接口，按理解应该执行 `selectImports()`。

但如果你真的在 `selectImports()` 上打断点调试，会发现一个尴尬的事实：

- 断点**停在了 `getAutoConfigurationEntry()`**（自动装配确实发生了）；
- 但 **`selectImports()` 压根没被调用**。

![断点实际停在 getAutoConfigurationEntry 方法](deferred-01-debug-entry.png)

![selectImports 方法上的断点并未命中](deferred-02-select-imports-not-hit.png)

实现了接口却不走接口方法？这不是 Bug，而是我们漏看了类图上的一个关键接口。

## 二、解谜：DeferredImportSelector

### 1. 再看一眼 @Import 的三种目标

| 导入类型 | 处理方式 |
| --- | --- |
| 普通类 / @Configuration | 直接注入该类型 |
| ImportSelector | 不注入自身，调用 `selectImports()`，返回的类名注入容器 |
| ImportBeanDefinitionRegistrar | 不注入自身，调用 `registerBeanDefinitions()` 手工注册 |

而 `AutoConfigurationImportSelector` 的实现结构是：

```
AutoConfigurationImportSelector
    implements DeferredImportSelector   ← 关键在这
                    extends ImportSelector
```


![AutoConfigurationImportSelector 的类图结构：实现了 DeferredImportSelector](deferred-03-class-diagram.png)

它实现的是 **DeferredImportSelector**——ImportSelector 的"延迟版"子接口，并且重写了 `getImportGroup()` 返回内部的 `AutoConfigurationGroup`。谜底就藏在这两层里。

### 2. 两个对照实验

**实验一：只实现 DeferredImportSelector，不重写 getImportGroup**

```java
public class MyDeferredImportSelector implements DeferredImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        System.out.println("selectImports方法执行了---->");
        return new String[0];
    }
}

@Configuration
@Import(MyDeferredImportSelector.class)
public class JavaConfig {
    public static void main(String[] args) {
        new AnnotationConfigApplicationContext(JavaConfig.class);
    }
}
```

结果：`selectImports` **照样执行**（只是时机延后了）。

![实验一输出：selectImports 方法执行了](deferred-04-exp1-output.png)

**实验二：重写 getImportGroup，提供 Group 实现**

```java
public class MyDeferredImportSelector implements DeferredImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        System.out.println("selectImports方法执行了---->");
        return new String[0];
    }

    @Override
    public Class<? extends Group> getImportGroup() {
        System.out.println("getImportGroup");
        return MyGroup.class;
    }

    public static class MyGroup implements Group {
        private final List<Entry> imports = new ArrayList<>();
        @Override
        public void process(AnnotationMetadata metadata, DeferredImportSelector selector) {
            System.out.println("Group.process 执行");
        }
        @Override
        public Iterable<Entry> selectImports() {
            System.out.println("Group.selectImports 执行");
            return imports;
        }
    }
}
```

结果：输出的是 `getImportGroup → Group.process → Group.selectImports`，**selector 自己的 selectImports 一次都不执行**。

![实验二输出：走的是 getImportGroup 与 Group 的方法，selectImports 未执行](deferred-05-exp2-output.png)

这正是 `AutoConfigurationImportSelector` 的情形：它提供了 `AutoConfigurationGroup`，真正的装配逻辑在 `Group.process()` 里调用 `getAutoConfigurationEntry()` 完成——所以断点停在 `getAutoConfigurationEntry`，而不是 `selectImports`。谜底揭晓。

### 3. 时机差异：这才是设计的关键

两种 Selector 的本质区别是**执行时机**：

- **ImportSelector**：在配置类中其他逻辑（`@Bean` 方法、`@ImportResource` 等的**解析**，注意是解析不是调用）处理**之前**执行；
- **DeferredImportSelector**：在**所有配置类的其他逻辑都处理完之后**才执行。


![DeferredImportSelector 是 ImportSelector 的扩展接口](deferred-06-hierarchy.png)

源码路径在 `ConfigurationClassParser`：

```
parse(candidates)
  ├─ 循环 processConfigurationClass(...)     // 解析每个配置类
  │    └─ processImports(...)                // 处理 @Import
  │         ├─ 普通 ImportSelector → 立即执行 selectImports，结果递归处理
  │         └─ DeferredImportSelector → deferredImportSelectorHandler.handle(...)
  │                                        // 只收集，不执行！
  └─ this.deferredImportSelectorHandler.process()   // 全部解析完，统一清算
       └─ processGroupImports()
            └─ Group.process(...) → getAutoConfigurationEntry(...)  // 自动装配在这里发生
```


顺着 Debug 顺序逐步验证这条路径。**parse 阶段：解析配置类、收集 Deferred 但不执行**：

![ConfigurationClassParser#parse 入口](deferred-07-parser-parse.png)

![进入 processConfigurationClass 处理配置类](deferred-08-process-config-class.png)

![doProcessConfigurationClass 的循环处理（一）](deferred-09-config-class-loop.png)

![doProcessConfigurationClass 的循环处理（二）](deferred-10-do-process-1.png)

![doProcessConfigurationClass 的循环处理（三）](deferred-11-do-process-2.png)

![doProcessConfigurationClass 的循环处理（四）](deferred-12-do-process-3.png)

![processImports：处理 @Import 注解的方法](deferred-13-process-imports.png)

![@Import 三种导入类型的分支逻辑](deferred-14-import-branches.png)

![ImportSelector 分支：区分普通与 Deferred 两种实现](deferred-15-selector-branch.png)

![DeferredImportSelector 交给 deferredImportSelectorHandler 处理](deferred-16-deferred-handle.png)

![handle 只是把实例收集存储起来，并不执行](deferred-17-deferred-collect.png)

**process 阶段：全部解析完，统一清算**：

![回到 parse 末尾：deferredImportSelectorHandler.process()](deferred-18-handler-process.png)

![进入 process 方法](deferred-19-process-method.png)

![register：按 Group 分组注册](deferred-20-register.png)

![processGroupImports：按组处理导入](deferred-21-process-group-imports.png)

![getImports：触发 Group 的 process](deferred-22-group-get-imports.png)

![Group.process 中调用 getAutoConfigurationEntry——自动装配真正执行的地方](deferred-23-group-process-entry.png)

### 4. 为什么自动配置必须"最后导入"

想通这一点，自动装配一文的一个结论才算真正落地：**`@ConditionalOnMissingBean` 的"用户定义优先"不是口号，是时序保证**。

自动配置类的条件判断依赖"容器里已经有哪些 BeanDefinition"。如果自动配置和用户配置同时解析，`@ConditionalOnMissingBean` 判断时用户的 `@Bean` 可能还没注册，官方兜底 Bean 就会误判"用户没定义"而抢先注册。

**Deferred 的设计让用户的配置类全部解析完、BeanDefinition 全部就位之后，自动配置才进场做条件判断**——用户优先从此有了机制保障。顺便，Group 机制还把多个 DeferredImportSelector 分组排序、批量处理，避免逐个解析的开销。

## 三、搭一套能写注释的源码环境

读源码不动手等于白读，动手的前提是本地源码环境。笔记基于 **2.2.5**（注意：**2.3.0 之前 Maven 构建，之后转 Gradle**，老教程的编译命令别照搬到新版本）。

### 1. 下载与编译

1. 从 [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) 下载对应 tag 的源码压缩包，解压后用 IDEA 打开；

![GitHub 上选择对应版本的 tag](env-01-github-tags.png)

![下载源码压缩包](env-02-download-zip.png)

![解压后导入 IDEA，修改 pom 版本号](env-03-idea-pom.png)

2. 根 pom 若提示 `disable.checks` 属性找不到，补一个：

```xml
<properties>
    <revision>2.2.5.snapshot</revision>
    <main.basedir>${basedir}</main.basedir>
    <disable.checks>true</disable.checks>
</properties>
```

3. 执行 `mvn clean install -DskipTests`；若报错提示某个 module 需要先安装，按提示先单独 install 该 module（通常是 build 辅助模块），再重跑整体编译。

![首次编译控制台报错（一）](env-04-mvn-error-1.png)

![首次编译控制台报错（二）：按提示先安装指定模块](env-05-mvn-error-2.png)

![按提示执行修复命令（一）](env-06-fix-command-1.png)

![按提示执行修复命令（二）](env-07-fix-command-2.png)

![重跑 mvn clean install -DskipTests 编译成功](env-08-mvn-success.png)

### 2. 在源码工程里做实验

编译成功后，直接在 `spring-boot-project` 下新建一个 module，加上 `spring-boot-starter-web` 依赖和启动类——它依赖的就是**你本地编译的源码**，断点进 `run()` 可以随意加注释。

![在 spring-boot-project 下创建自己的 module](env-09-create-module.png)

![module 中添加 starter 依赖](env-10-module-dependency.png)

![添加启动类](env-11-module-main-class.png)

![项目正常启动](env-12-module-run.png)

![点进 run 方法，可以直接在源码里加注释](env-13-add-comments.png)

### 3. 让外部项目关联本地源码

自己的业务项目照常声明官方依赖（版本与编译版本一致），然后在 IDEA 的 Project Structure → Libraries 里把对应 jar 的 Sources 路径指向本地源码目录。这样业务项目断点进去的就是**带你自己注释的源码**。

![外部项目关联本地源码（一）：打开 Project Structure](env-14-associate-sources-1.png)

![外部项目关联本地源码（二）：定位对应 Library](env-15-associate-sources-2.png)

![外部项目关联本地源码（三）：Sources 指向本地源码目录](env-16-associate-sources-3.png)

![在本地源码中修改代码](env-17-modify-source.png)

![业务项目运行时修改生效](env-18-modified-effect.png)

## 四、run 方法源码主线

有了环境，回到主线。入口大家都熟：

```java
@SpringBootApplication
public class StartApplication {
    public static void main(String[] args) {
        SpringApplication.run(StartApplication.class, args);
    }
}
```

`run` 静态方法内部就是 `new SpringApplication(primarySources).run(args)`——先构造器，再实例 run。下面是 2.2.5 的 run 方法主干（注释版，十五步地图见[图解篇](/posts/2026-12-17-spring-boot-startup-flow/)，这里只标注解和源码里值得注意的细节）：

![静态 run(Class, args) 重载：封装为数组后调用实例 run](run-01-run-source.png)

```java
public ConfigurableApplicationContext run(String... args) {
    StopWatch stopWatch = new StopWatch();
    stopWatch.start();                                    // ① 计时
    ConfigurableApplicationContext context = null;
    Collection<SpringBootExceptionReporter> exceptionReporters = new ArrayList<>();
    configureHeadlessProperty();                          // ② headless
    SpringApplicationRunListeners listeners = getRunListeners(args);
    listeners.starting();                                 // ③ RunListeners + starting 事件
    try {
        ApplicationArguments applicationArguments = new DefaultApplicationArguments(args); // ④
        ConfigurableEnvironment environment = prepareEnvironment(listeners, applicationArguments); // ⑤
        configureIgnoreBeanInfo(environment);             // ⑥
        Banner printedBanner = printBanner(environment);  // ⑦
        context = createApplicationContext();             // ⑧
        exceptionReporters = getSpringFactoriesInstances( // ⑨ 又是 spring.factories！
                SpringBootExceptionReporter.class,
                new Class[]{ConfigurableApplicationContext.class}, context);
        prepareContext(context, environment, listeners, applicationArguments, printedBanner); // ⑩
        refreshContext(context);                          // ⑪ 定乾坤：Spring 容器初始化
        afterRefresh(context, applicationArguments);      // ⑫ 默认空实现
        stopWatch.stop();                                 // ⑬
        if (this.logStartupInfo) {
            new StartupInfoLogger(this.mainApplicationClass)
                    .logStarted(getApplicationLog(), stopWatch); // "Started xxx in N seconds"
        }
        listeners.started(context);                       // ⑭
        callRunners(context, applicationArguments);       // Runner 在这执行
    } catch (Throwable ex) {
        handleRunFailure(context, ex, exceptionReporters, listeners);
        throw new IllegalStateException(ex);
    }
    try {
        listeners.running(context);                       // ⑮
    } catch (Throwable ex) {
        handleRunFailure(context, ex, exceptionReporters, null); // 注意：listeners 传 null
        throw new IllegalStateException(ex);
    }
    return context;
}
```

图解篇没展开、源码里才看得到的三个细节：

1. **两段 try 块，失败处理不同**：主流程失败时 `handleRunFailure` 会带上 listeners（广播 failed 事件）；而 `running()` 阶段失败时 listeners 传 **null**——因为"running 广播"本身就在失败中，不能再靠它广播失败；
2. **"Started xxx in N seconds" 的出处**：`StartupInfoLogger.logStarted()`，用的正是构造器里反推出的 `mainApplicationClass`——四件事之一在这兑现；
3. **exceptionReporters 也走 `getSpringFactoriesInstances`**：SPI 机制在 run 里至少出现三次（RunListener、ExceptionReporter、构造器里的 Initializer/Listener），spring.factories 真是 Boot 的万能胶水。

## 五、构造器四件事的源码细节

![SpringBoot 启动流程总览图（构造器四件事在整体流程中的位置）](ctor-00-startup-diagram.png)

```java
public SpringApplication(ResourceLoader resourceLoader, Class<?>... primarySources) {
    this.resourceLoader = resourceLoader;                 // 通常为 null
    Assert.notNull(primarySources, "PrimarySources must not be null");
    this.primarySources = new LinkedHashSet<>(Arrays.asList(primarySources));
    this.webApplicationType = WebApplicationType.deduceFromClasspath();  // ① 推断类型
    setInitializers((Collection) getSpringFactoriesInstances(
            ApplicationContextInitializer.class));        // ② 加载初始化器
    setListeners((Collection) getSpringFactoriesInstances(
            ApplicationListener.class));                  // ③ 加载监听器
    this.mainApplicationClass = deduceMainApplicationClass(); // ④ 反推主类
}
```


![SpringApplication 构造器源码](ctor-01-constructor.png)

### 1. deduceFromClasspath：类型是"闻"出来的

```java
static WebApplicationType deduceFromClasspath() {
    if (ClassUtils.isPresent(WEBFLUX_INDICATOR_CLASS, null)
            && !ClassUtils.isPresent(WEBMVC_INDICATOR_CLASS, null)
            && !ClassUtils.isPresent(JERSEY_INDICATOR_CLASS, null)) {
        return WebApplicationType.REACTIVE;
    }
    for (String className : SERVLET_INDICATOR_CLASSES) {
        if (!ClassUtils.isPresent(className, null)) {
            return WebApplicationType.NONE;
        }
    }
    return WebApplicationType.SERVLET;
}
```

指示类都是写死的全类名常量：WEBFLUX 是 `DispatcherHandler`，WEBMVC 是 `DispatcherServlet`，JERSEY 是 Jersey 的 `ResourceConfig`；`ClassUtils.isPresent` 本质就是尝试 `Class.forName`，加载得到返回 true。

![WebApplicationType 中的指示类常量定义](ctor-02-indicator-constants.png)

![ClassUtils.isPresent：尝试加载 Class，存在返回 true](ctor-03-is-present.png)

判定规则翻译成人话：

- **只有 webflux、没有 webmvc 也没有 jersey → REACTIVE**；
- Servlet 指示类（`javax.servlet.Servlet`、`ConfigurableWebApplicationContext`）**缺任何一个 → NONE**；
- 否则 → **SERVLET**。

推论：**同时引入 web 和 webflux，SERVLET 赢**——webflux 想生效必须没有 `DispatcherServlet`。这解释了混引依赖时的"迷惑行为"。

![deduceFromClasspath 的完整推导逻辑](ctor-04-deduce-logic.png)

### 2. getSpringFactoriesInstances：四步流水线

```java
private <T> Collection<T> getSpringFactoriesInstances(
        Class<T> type, Class<?>[] parameterTypes, Object... args) {
    ClassLoader classLoader = getClassLoader();
    // ① 按 key 读全 classpath 的 spring.factories，LinkedHashSet 去重
    Set<String> names = new LinkedHashSet<>(
            SpringFactoriesLoader.loadFactoryNames(type, classLoader));
    // ② 反射实例化
    List<T> instances = createSpringFactoriesInstances(
            type, parameterTypes, classLoader, args, names);
    // ③ 按 @Order/Ordered 排序
    AnnotationAwareOrderComparator.sort(instances);
    return instances;
}
```


![setInitializers：按 ApplicationContextInitializer 类型加载](ctor-05-initializers-loading.png)

`loadFactoryNames` 底层的 `loadSpringFactories` 会把**所有 jar 的 spring.factories 全量读进内存 Map 并缓存**，再 `getOrDefault(key)` 取所需——"全量读、按 key 取"，这就是自动装配一文说的 Spring 版 SPI 优于 JDK SPI 的地方。

![进入 SpringFactoriesLoader.loadFactoryNames](ctor-06-load-factory-names.png)

![loadSpringFactories：加载所有 spring.factories](ctor-07-load-spring-factories.png)

![Debug 视角：全量加载进内存 Map](ctor-08-load-debug.png)

![getOrDefault：只取所需 key 的数据](ctor-09-get-or-default.png)

![getOrDefault 内部实现](ctor-10-get-or-default-inner.png)

![createSpringFactoriesInstances：反射创建实例（一）](ctor-11-create-instances-1.png)

![createSpringFactoriesInstances：反射创建实例（二）](ctor-12-create-instances-2.png)

以 Initializer 为例，2.2.5 默认加载的有（spring-boot 与 spring-boot-autoconfigure 两个 jar 各贡献一份，同 key 合并）：

```properties
org.springframework.context.ApplicationContextInitializer=\
  org.springframework.boot.context.ConfigurationWarningsApplicationContextInitializer,\
  org.springframework.boot.context.ContextIdApplicationContextInitializer,\
  org.springframework.boot.context.config.DelegatingApplicationContextInitializer,\
  org.springframework.boot.rsocket.context.RSocketPortInfoApplicationContextInitializer,\
  org.springframework.boot.web.context.ServerPortInfoApplicationContextInitializer,\
  org.springframework.boot.autoconfigure.SharedMetadataReaderFactoryContextInitializer,\
  org.springframework.boot.autoconfigure.logging.ConditionEvaluationReportLoggingListener
```

眼熟一下 `ConditionEvaluationReportLoggingListener`：启动日志里那份 **CONDITIONS EVALUATION REPORT**（自动配置条件评估报告）就是它输出的，排查"为什么我的 Bean 没装配"就靠它。

![实例最终存储在 SpringApplication 的 initializers 属性中](ctor-13-initializers-field.png)

### 3. setListeners：同一台机器，换个模具

与 setInitializers 完全同构，只是传入的 key 换成 `ApplicationListener`，加载结果存进 `listeners` 成员变量。`ClearCachesApplicationListener`、`ConfigFileApplicationListener`（2.2.5 里配置文件加载就是它）、`LoggingApplicationListener` 等都在默认名单里。

![setListeners：同一方法，传入 ApplicationListener 类型](ctor-14-set-listeners.png)

![加载结果存储在 listeners 属性中](ctor-15-listeners-field.png)

![默认加载的监听器名单](ctor-16-default-listeners.png)

### 4. deduceMainApplicationClass：栈帧里找 main

```java
private Class<?> deduceMainApplicationClass() {
    try {
        StackTraceElement[] stackTrace = new RuntimeException().getStackTrace();
        for (StackTraceElement stackTraceElement : stackTrace) {
            if ("main".equals(stackTraceElement.getMethodName())) {
                return Class.forName(stackTraceElement.getClassName());
            }
        }
    } catch (ClassNotFoundException ex) {
        // Swallow and continue
    }
    return null;
}
```


![Debug 视角：StackTrace 记录了完整方法调用链路](ctor-17-stack-trace-debug.png)

new 一个异常不为抛出，只为拿**方法调用栈**——从栈顶往下找第一个方法名为 `main` 的帧，其类名就是启动类。简单粗暴但有效，也是"日志里能打印启动类名"的来源。

![遍历栈帧，找到方法名为 main 的那一帧](ctor-18-deduce-main.png)

## 六、小结

1. **断点不进 selectImports 不是 Bug**：AutoConfigurationImportSelector 实现的是 DeferredImportSelector 且提供了 Group，真正入口在 `Group.process → getAutoConfigurationEntry`；
2. **ImportSelector 先行，DeferredImportSelector 殿后**：后者等所有配置类解析完才执行，这是 `@ConditionalOnMissingBean`"用户优先"的时序保障；
3. 源码环境：2.3 前 Maven / 之后 Gradle，`disable.checks` 补属性、`mvn clean install -DskipTests`，业务项目关联本地 Sources 即可边用边注释；
4. run 主干之外注意：两段 try 的失败处理差异、StartupInfoLogger、SPI 在 run 中反复出现；
5. 构造器细节：类型推断看指示类（web+webflux 并存时 SERVLET 赢）、SPI 四步流水线（读→去重→反射→排序）、栈帧反推 main 类。

系列阅读：[自动装配原理](/posts/2026-12-17-spring-boot-auto-configuration/)（装配了什么、怎么过滤）→ [启动流程图图解](/posts/2026-12-17-spring-boot-startup-flow/)（十五步地图）→ 本篇（地图背后的源码与设计动机）→ [Spring 容器启动流程](/posts/2026-12-17-spring-container-startup-flow/)（refresh 内部生产线）。
