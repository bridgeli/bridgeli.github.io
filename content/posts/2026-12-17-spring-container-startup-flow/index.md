---
title: 一张图讲透 Spring 容器启动流程：BeanDefinition、Bean 生命周期与那些必须搞懂的扩展点
author: Bridge Li
type: post
date: 2026-12-17T22:26:00+08:00
categories:
  - Spring
tags:
  - IOC
  - Bean生命周期
  - BeanPostProcessor
  - BeanFactoryPostProcessor
  - refresh
---

> **本文写给谁看**：天天写 `@Autowired`，但被问"Spring 启动时到底发生了什么"、"BeanFactoryPostProcessor 和 BeanPostProcessor 有什么区别"、"我想在某个阶段插一脚该用哪个扩展点"就含糊的同学。
> **读完你能收获**：① 一张图串起 Spring 容器的完整生产线；② 分清 BeanDefinition 与 Bean、BeanFactory 与 FactoryBean、实例化与初始化；③ 掌握每个阶段对应的扩展点及典型用途；④ 能对照 `AbstractApplicationContext#refresh()` 源码验证全图。
>
> 文中配图整理自马士兵教育（mashibing.com）Spring 课程课件。

## 一、先看全景图

![Spring 容器启动流程全景：技术演进、IOC 容器本质、BeanDefinition 解析到 Bean 生产与各扩展点](spring-container-startup-flow.png)

这张图信息量很大，其实分三层：

- **上半部分**：Spring 为什么存在——技术演进史与 IOC 容器的本质（一个按需生产对象的工厂）；
- **下半部分**：容器内部的生产流水线——定义信息解析 → BeanDefinition → 实例化 → 初始化，以及沿途的扩展点；
- **红字点题**：**"作为一个框架，扩展性是必须要重点考虑的东西"**——这是整张图的灵魂，Spring 的强大不在功能多，而在于每个阶段都给你留了插入自定义逻辑的口子。

下面按这三层展开。

## 二、上半图：Spring 从哪来，本质是什么

### 1. 一部"偷懒"史

图的左上角是一条演进链：

```
Servlet → EJB → Struts → SpringMVC → SpringBoot
```

每一代技术都在解决上一代的繁琐：Servlet 时代手写请求分发和参数绑定；EJB 想用分布式组件模型统一企业开发，结果笨重到令人发指；Struts 把 MVC 做轻了但配置依旧繁琐；SpringMVC 配合注解大幅简化；SpringBoot 干脆连配置都替你猜好——**约定优于配置，起步即脚手架**。

图里那两个红词很传神：**"偷懒"**（框架演进的原始动力就是让开发者少写样板代码）和**"注解"**（从 XML 到 `@Configuration` + `@Bean`，配置本身也越来越省事）。

### 2. SpringBoot 只是脚手架，底座是 Spring

图中 SpringBoot 的箭头指向 Spring：**SpringBoot 没有发明新的编程模型，它只是让 Spring 开箱即用**。真正的核心始终是 Spring 的两大件：

- **IOC（控制反转）**：对象的创建和依赖组装不再由你 `new`，交给容器；
- **AOP（面向切面）**：横切逻辑（事务、日志、鉴权）与业务解耦。

### 3. 容器的本质：一个按需生产对象的工厂

图中 `new → 工厂 → 容器` 这条线在说：你原来自己 `new` 对象，现在把 `new` 这件事外包给工厂（容器）。容器接管之后带来两个能力：

- **生产对象**：统一创建、组装、管理生命周期；
- **按照需求来生产对象**：单例还是多例（scope）、饿汉还是懒加载（lazy）、要不要代理增强——都是"需求"，容器按需定制。

图下方"美女 ↔ 美男"的比喻说的是**对象之间的相互依赖**：A 引用 B、B 又引用 A，自己 `new` 时这种纠缠要手工小心处理，而容器统一组装依赖（这也是后面三级缓存解决循环依赖故事的起点）。

## 三、下半图：容器内部的生产流水线

这是全图的主干，从左往右读：

```
xml / 注解 / java配置类
        │  BeanDefinitionReader（定义信息的解析）
        ▼
  BeanDefinition（对象的定义信息）
        │  BeanFactory（反射：getConstructor() → newInstance()）
        ▼
  实例化 → 设置属性、解决依赖 → 初始化 → 成品 Bean
```

### 1. 三种原料，一种中间产物：BeanDefinition

对象的"定义信息"可以有三种来源：**XML、注解（@Component 扫描）、Java 配置类（@Configuration + @Bean）**。殊途同归，都被 **BeanDefinitionReader**（及扫描器）解析成统一的 **BeanDefinition**。

BeanDefinition 记录的是"配方"而非"成品"：类名、scope、是否懒加载、依赖谁、初始化/销毁方法名、属性值……**Spring 把"怎么描述一个对象"和"怎么创建一个对象"解耦了**——不管你用什么姿势写配置，容器内部只认 BeanDefinition 这一种格式。

### 2. BeanFactory：照配方生产的车间

图中 BeanFactory 框里贴着一段代码（课件原文如此，`Psserson` 是笔误）：

```java
Constructor con = Class.getConstructor();
Person person = con.newInstance();
```

点破了容器的"魔法"本质：**反射**。BeanFactory 拿着 BeanDefinition，反射调构造器创建实例。所谓 IOC 容器，剥掉层层封装，核心就是"**读配置 → 反射建对象 → 装配依赖**"这三板斧，其余全是围绕它的工程化增强。

### 3. 实例化 ≠ 初始化

图右侧专门画了 `实例化 → 初始化` 两个框，这是最容易被混为一谈的一对概念：

- **实例化（Instantiation）**：调构造器，堆里有了这个对象，但属性还是 null、依赖还没注入——"毛坯房"；
- **初始化（Initialization）**：设置属性、解决依赖（populateBean），再执行各种初始化回调——"装修入住"。

记住这个区分，下面的扩展点才不会张冠李戴。

## 四、红字点题：想在某个阶段做点独特的事，怎么办?

图中原话："**在整个 Spring 的框架中，如果想在某些阶段做一些独特的事情，应该怎么做？**"答案就是沿着流水线布置的四类扩展点。

### 1. BeanFactoryPostProcessor：改配方（BeanDefinition 阶段）

图中它的箭头指向**定义解析之后、实例化之前**的位置。此时所有 BeanDefinition 已就位、但还没有任何 Bean 被创建，你可以**修改配方本身**：

```java
@Component
public class MyBeanFactoryPostProcessor implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory bf) {
        BeanDefinition bd = bf.getBeanDefinition("userService");
        bd.setLazyInit(true); // 改配方：让它懒加载
    }
}
```

典型代表：`PropertySourcesPlaceholderConfigurer`（替换 `${}` 占位符）。子接口 `BeanDefinitionRegistryPostProcessor` 更进一步，能**注册新的 BeanDefinition**——MyBatis 的 `MapperScannerConfigurer` 就是靠它把 Mapper 接口批量注册进容器的。

### 2. BeanPostProcessor：改成品（Bean 生命周期阶段）

图中右侧大括号把"创建对象 → 初始化之前执行 → 初始化 → 初始化之后执行"整段括起来，标注 **BeanPostProcessor（后置处理器/增强器）**。它对**每一个 Bean** 的两个时机生效：

| 时机 | 方法 | 在这发生的著名事件 |
| --- | --- | --- |
| 初始化之前 | `postProcessBeforeInitialization` | `@PostConstruct`、Aware 回调（由对应的处理器实现） |
| 初始化之后 | `postProcessAfterInitialization` | **AOP 代理在这里生成**（`AbstractAutoProxyCreator`） |

夹在中间的"初始化"指：`InitializingBean#afterPropertiesSet()` → 自定义 `init-method`。完整顺序：

```
实例化（构造器）
  → 设置属性、解决依赖（@Autowired 注入）
  → Aware 回调（BeanNameAware / ApplicationContextAware …）
  → BeanPostProcessor#postProcessBeforeInitialization（含 @PostConstruct）
  → afterPropertiesSet / init-method
  → BeanPostProcessor#postProcessAfterInitialization（AOP 代理）
  → 使用中…
  → @PreDestroy / DisposableBean#destroy / destroy-method
```

**一句话区分两者：BeanFactoryPostProcessor 面向"配方"，动的是 BeanDefinition，全场只跑一轮；BeanPostProcessor 面向"成品"，动的是 Bean 实例，每个 Bean 都要过一遍。**

### 3. FactoryBean：定制生产工艺

图右上角单独放着 **FactoryBean**，注意它和 BeanFactory 的区别（经典面试题）：

- **BeanFactory**：容器本身，生产所有 Bean 的总车间；
- **FactoryBean**：一个**特殊的 Bean**，它是"生产某个复杂对象的私人工艺"。当对象的创建过程复杂到反射构造器搞不定（比如 MyBatis 的 `SqlSessionFactory`、各种 RPC 客户端代理），就写一个 FactoryBean，把工艺封装在 `getObject()` 里。

```java
@Component("car")
public class CarFactoryBean implements FactoryBean<Car> {
    @Override
    public Car getObject() { return new Car(/* 复杂构建过程 */); }
    @Override
    public Class<?> getObjectType() { return Car.class; }
}
```

`getBean("car")` 拿到的是 `getObject()` 的产品 Car；想拿工厂本身，加 `&` 前缀：`getBean("&car")`。

### 4. 监听器：观察者模式贯穿全程

图底部的回答之一：**监听器（观察者模式）**。容器把启动过程的关键节点广播成事件，你订阅即可，无需侵入主流程：

```java
@Component
public class ReadyListener implements ApplicationListener<ContextRefreshedEvent> {
    @Override
    public void onApplicationEvent(ContextRefreshedEvent event) {
        // 容器刷新完成，所有单例已就绪：预热缓存、启动定时任务…
    }
}
```

SpringBoot 的 `SpringApplication.run()` 沿途还有 `ApplicationEnvironmentPreparedEvent`、`ApplicationStartedEvent`、`ApplicationReadyEvent` 等一整套事件，配合 `Environment`（图右下角，统一抽象配置与 Profile）构成完整的启动生命周期。

## 五、对照源码：refresh() 就是这张图

图左下角的备注说得很实在：**"通过整体这个图去验证 AbstractApplicationContext 类中的 Refresh() 方法，你会看到跟我的描述是一样的"**。把 `refresh()` 的主干步骤对号入座：

| refresh() 步骤 | 对应图中环节 |
| --- | --- |
| `obtainFreshBeanFactory()` | 解析 xml/注解/配置类 → BeanDefinition 注册 |
| `invokeBeanFactoryPostProcessors()` | **BeanFactoryPostProcessor** 改配方 |
| `registerBeanPostProcessors()` | 注册 **BeanPostProcessor**（先注册不执行） |
| `initApplicationEventMulticaster()` / `registerListeners()` | **监听器**体系就位 |
| `onRefresh()` | SpringBoot 在此启动内嵌 Tomcat |
| `finishBeanFactoryInitialization()` | **实例化所有非懒加载单例**：实例化→属性→初始化，全程过 BeanPostProcessor |
| `finishRefresh()` | 发布 `ContextRefreshedEvent` |

建议开着 IDE 在 `finishBeanFactoryInitialization()` 打断点，跟一遍 `getBean → doGetBean → createBean → populateBean → initializeBean`，图、文、源码三者互相印证，这条流水线就真正长在你脑子里了。

## 六、小结：想在哪个阶段做事，就用哪个扩展点

| 你想做的事 | 用的扩展点 |
| --- | --- |
| 修改 Bean 的定义（scope、lazy、属性占位符） | BeanFactoryPostProcessor |
| 动态注册新的 Bean 定义（如 Mapper 接口） | BeanDefinitionRegistryPostProcessor |
| 复杂对象的定制创建 | FactoryBean |
| 每个 Bean 初始化前后的统一加工（代理、校验、埋点） | BeanPostProcessor |
| 单个 Bean 自己的初始化/销毁逻辑 | @PostConstruct / InitializingBean / init-method |
| 容器级节点的响应（启动完成、环境就绪） | ApplicationListener / 事件监听 |

核心记忆点：

1. SpringBoot 是脚手架，核心仍是 Spring 的 **IOC + AOP**；容器本质是"读配置 → 反射建对象 → 装配依赖"的工厂；
2. **BeanDefinition 是配方，Bean 是成品**，三种配置来源统一解析成配方，这是解耦的关键；
3. **实例化（构造）≠ 初始化（属性 + 回调）**，中间隔着依赖注入；
4. **改配方用 BeanFactoryPostProcessor，改成品用 BeanPostProcessor**，AOP 代理诞生于初始化之后；
5. 框架的生命力在于扩展性——Spring 把每个阶段都开了口，**理解流水线的分段，比背 API 更重要**。
