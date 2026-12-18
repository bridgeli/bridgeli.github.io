---
title: SpringBoot 自动装配原理：从 JDK SPI 到 spring.factories，源码主线与手写 Starter 实战
author: Bridge Li
type: post
date: 2026-12-17T22:24:00+08:00
categories:
  - Spring
tags:
  - SpringBoot
  - 自动装配
  - SPI
  - EnableAutoConfiguration
  - Starter
---

> **本文写给谁看**：加个 starter、写两行 yml、`@Autowired` 就能用，但被问"RedisTemplate 是什么时候进容器的"、"spring.factories 和 JDK SPI 什么关系"、"让你写个 starter 你怎么写"就卡壳的同学。
> **读完你能收获**：① 搞懂 JDK SPI 的 ServiceLoader 源码主线；② 理解 SpringFactoriesLoader 相比 JDK SPI 好在哪；③ 顺着 `@EnableAutoConfiguration → AutoConfigurationImportSelector` 走通自动装配全流程；④ 掌握条件注解与元数据过滤的提速原理；⑤ 亲手写一个带配置提示的 Starter。
>
> 本文整理自马士兵教育（mashibing.com）Spring 课程笔记，代码已修正原笔记中的笔误并统一到一致的可运行版本。

## 一、现象：RedisTemplate 凭什么能直接注入

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

```yaml
spring:
  redis:
    host: 127.0.0.1
    port: 6379
```

```java
@Autowired
private RedisTemplate<String, String> redisTemplate; // 直接就能用
```

你没写任何 `@Bean`，`RedisTemplate` 却就在容器里。**所谓自动装配，就是自动把 classpath 下依赖包相关的 Bean 装载进 IOC 容器**。它是怎么做到的？答案藏在一条链路里：

```
@SpringBootApplication
  → @EnableAutoConfiguration
    → @Import(AutoConfigurationImportSelector.class)
      → SpringFactoriesLoader 读 spring.factories
        → 条件注解过滤
          → 幸存的 @Configuration 进容器
```

要看懂这条链，得先补一块地基：SPI。

## 二、地基：JDK SPI 与 ServiceLoader

**SPI（Service Provider Interface）**是一种服务发现机制：在 classpath 的 `META-INF/services/` 目录下放文件，**文件名 = 接口全限定名，文件内容 = 实现类全限定名**，`ServiceLoader` 就能自动发现并加载实现。JDBC 驱动加载、Dubbo 扩展点都基于这个思想。

### 1. 用法三步走

定义接口（单独一个 jar）：

```java
public interface BaseData {
    void baseURL();
}
```


![SPI 接口项目结构](spi-01-interface-project.png)

实现方引入接口 jar，写实现，并在 `resources/META-INF/services/` 下创建名为 `com.example.spi.BaseData` 的文件，内容写实现类全路径：

```java
public class MySQLData implements BaseData {
    @Override
    public void baseURL() {
        System.out.println("mysql 的扩展实现....");
    }
}
```


![META-INF/services 下以接口全限定名命名的文件，内容为实现类全路径](spi-02-services-file.png)

![再创建第二个扩展实现（同样的套路）](spi-03-second-impl.png)

使用方只需：

```java
ServiceLoader<BaseData> providers = ServiceLoader.load(BaseData.class);
for (BaseData next : providers) {
    next.baseURL();
}
```


![引入不同实现依赖时的运行结果（一）](spi-04-run-result-1.png)

![引入不同实现依赖时的运行结果（二）：代码不变，行为随依赖切换](spi-05-run-result-2.png)

**换实现 = 换依赖 jar**，使用方代码一行不改——这就是"面向接口编程 + 服务发现"的威力。

### 2. ServiceLoader 源码主线

类结构里最关键的两个字段：

```java
private static final String PREFIX = "META-INF/services/";
// 保存已加载的服务实例（缓存）
private LinkedHashMap<String, S> providers = new LinkedHashMap<>();
// 真正干活的内部类：懒加载迭代器
private LazyIterator lookupIterator;
```

`load()` → 构造器 → `reload()`：清空缓存、new 一个 `LazyIterator`。**注意此时一个实现类都还没加载**，真正的查找和实例化都推迟到迭代时：

- `hasNext()` → `LazyIterator#hasNextService()`：拼出 `PREFIX + 接口全名` 的资源路径，用类加载器拿到所有 jar 中该文件的 URL，逐行解析出实现类名；
- `next()` → `LazyIterator#nextService()`：

```java
Class<?> c = Class.forName(cn, false, loader); // 加载类
S p = service.cast(c.newInstance());           // 反射实例化
providers.put(cn, p);                          // 缓存
return p;
```

一句话：**读文件 → 拿全类名 → 反射实例化 → 缓存**，全程懒加载。

### 3. JDK SPI 的不足

- 迭代器会把**所有实现一股脑实例化**，不能按需选择某一个；
- 没有排序、没有条件装配、更谈不上依赖注入——它只负责"发现"，不负责"装配"。

这两点正是 Spring 要改进的地方。

## 三、Spring 版 SPI：SpringFactoriesLoader

`SpringFactoriesLoader` 干的事和 ServiceLoader 同构，但配置文件换成 `META-INF/spring.factories`，格式从"一文件一接口"变成 **key=value 的多组映射**：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.example.practice.MashibingConfig
```

**相比 JDK SPI 的关键改进：按 key 加载**。JDK SPI 遍历某接口的全部实现；SpringFactoriesLoader 把全 classpath 的 spring.factories 汇总成 Map 后，**要哪个 key 取哪个 key**，互不干扰——同一份文件既能声明自动配置类，也能声明初始化器、监听器（[Boot 启动流程一文](/posts/2026-12-17-spring-boot-startup-flow/)里构造器加载 Initializer/Listener 走的就是它）。

原笔记有个很直观的小实验：把含 `MashibingConfig`（`@Configuration` + `@Bean`）的普通 jar 依赖进 Boot 工程，`getBean` 报错——**jar 在 classpath 上 ≠ Bean 在容器里**；在该 jar 的 spring.factories 里声明 `EnableAutoConfiguration=MashibingConfig` 后重新打包，Bean 就出现了。这个对照实验值得亲手做一遍。

## 四、源码主线：@EnableAutoConfiguration 如何搬 Bean

### 1. 入口：三种 @Import

`@SpringBootApplication` 组合了 `@EnableAutoConfiguration`，后者核心是：

```java
@Import(AutoConfigurationImportSelector.class)
public @interface EnableAutoConfiguration { ... }
```

`@Import` 支持三种目标，这是理解一切 `@Enable*` 注解的钥匙：

| 类型 | 作用 |
| --- | --- |
| 普通类 / @Configuration | 静态导入，写死哪些就进哪些 |
| **ImportSelector** | `selectImports()` 返回类名数组，**动态**决定导入谁，能拿到注解元数据做判断 |
| ImportBeanDefinitionRegistrar | 更底层，直接手工注册 BeanDefinition（MyBatis 扫 Mapper 用的就是它） |

自动装配选了第二种——因为"导入哪些配置类"必须运行时根据 classpath 决定。

### 2. selectImports → getAutoConfigurationEntry

```java
public String[] selectImports(AnnotationMetadata metadata) {
    if (!isEnabled(metadata)) return NO_IMPORTS;
    // ① 加载过滤元数据（spring-autoconfigure-metadata.properties）
    AutoConfigurationMetadata autoConfigurationMetadata =
            AutoConfigurationMetadataLoader.loadMetadata(this.beanClassLoader);
    // ② 算出最终要导入的配置类名单
    AutoConfigurationEntry entry =
            getAutoConfigurationEntry(autoConfigurationMetadata, metadata);
    return StringUtils.toStringArray(entry.getConfigurations());
}
```

`getAutoConfigurationEntry` 是整条链的心脏，五步流水线：

```java
// 1. 收集候选：SpringFactoriesLoader 加载所有 jar 中
//    key = EnableAutoConfiguration 的 value（2.x 有 120+ 个候选）
List<String> configurations = getCandidateConfigurations(metadata, attributes);
// 2. 去重
configurations = removeDuplicates(configurations);
// 3. 剔除显式排除的（exclude 属性 / spring.autoconfigure.exclude）
Set<String> exclusions = getExclusions(metadata, attributes);
configurations.removeAll(exclusions);
// 4. 条件过滤：结合元数据检查 @ConditionalOnClass 等，不满足的踢掉
configurations = getConfigurationClassFilter().filter(configurations);
// 5. 广播 AutoConfigurationImportEvent（给监听器一个知情/干预的机会）
fireAutoConfigurationImportEvents(configurations, exclusions);
```

**收集 → 去重 → 排除 → 过滤 → 广播**，幸存者的类名数组返回给 `@Import`，这些 `@Configuration` 随后在 refresh 中被解析，里面的 `@Bean`（如 `RedisTemplate`）就进了容器——第一节的问题至此闭环。

### 3. 条件注解：装配的"开关面板"

第 4 步过滤靠的是 `@Conditional` 家族：

| 注解 | 生效条件 |
| --- | --- |
| `@ConditionalOnClass` | classpath 存在指定类 |
| `@ConditionalOnMissingClass` | classpath 不存在指定类 |
| `@ConditionalOnBean` | 容器中已有指定 Bean |
| `@ConditionalOnMissingBean` | 容器中没有指定 Bean（**用户自定义优先**的关键） |
| `@ConditionalOnProperty` | 配置属性满足条件 |
| `@ConditionalOnWebApplication` | 是 Web 应用 |

`@ConditionalOnMissingBean` 尤其值得圈起来：官方自动配置全都"让用户先定义，用户没定义我才兜底"——**约定优于配置，但约定永远给用户让路**。

### 4. 元数据过滤：为什么还要一个 properties 文件

候选有一百多个，如果每个都真正加载类、解析注解再判断条件，启动会明显变慢。所以 Boot 预先把条件"抄小抄"到 `spring-autoconfigure-metadata.properties`：

```properties
# 格式：自动配置类全名.条件=值
com.example.practice.MashibingConfig.ConditionalOnClass=com.example.TestClass
```

过滤阶段**只读这份轻量元数据就能否决大多数候选**，类都不用加载。原笔记的实验很说明问题：给配置类加上 `ConditionalOnClass=TestClass` 后，classpath 没有 `TestClass` 时 Bean 消失；建一个空的 `TestClass` 再跑，Bean 又回来了。**条件过滤的本质：用"不加载"换启动速度**。

## 五、实战：手写一个 format-spring-boot-starter

理解原理最好的方式是造一个轮子。目标：依赖即用的对象格式化模板，有 fastjson 就输出 JSON，没有就 toString，支持 yml 配置和 IDE 提示。

> 命名约定：官方 starter 叫 `spring-boot-starter-xxx`，第三方叫 `xxx-spring-boot-starter`，别抢官方的命名空间。

### 1. 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>fastjson</artifactId>
    <version>1.2.83</version>
    <optional>true</optional> <!-- 可选：用不用 JSON 由使用方决定 -->
</dependency>
```

### 2. 接口与两个实现

```java
public interface FormatProcessor {
    <T> String format(T obj);
}

public class JsonFormatProcessor implements FormatProcessor {
    @Override
    public <T> String format(T obj) {
        return "JsonFormatProcessor:" + JSON.toJSONString(obj);
    }
}

public class StringFormatProcessor implements FormatProcessor {
    @Override
    public <T> String format(T obj) {
        return "StringFormatProcessor:" + obj;
    }
}
```

### 3. 自动配置类：条件注解实战

```java
@Configuration
public class FormatAutoConfiguration {

    @Bean
    @Primary
    @ConditionalOnMissingClass("com.alibaba.fastjson.JSON")
    public FormatProcessor stringFormatProcessor() {
        return new StringFormatProcessor();
    }

    @Bean
    @ConditionalOnClass(name = "com.alibaba.fastjson.JSON")
    public FormatProcessor jsonFormatProcessor() {
        return new JsonFormatProcessor();
    }
}
```

细节：`@ConditionalOnClass` 用 **name 字符串**而不是 `JSON.class`——后者在没引 fastjson 的环境里解析注解本身就会抛 `NoClassDefFoundError`，字符串形式配合 ASM 读字节码才能安全判断。

模板类把处理器包一层对外提供：

```java
public class HelloFormatTemplate {
    private final FormatProcessor formatProcessor;

    public HelloFormatTemplate(FormatProcessor processor) {
        this.formatProcessor = processor;
    }

    public <T> String doFormat(T obj) {
        return "Execute format:<br>Object format result:" + formatProcessor.format(obj);
    }
}
```

### 4. 注册进 spring.factories

`resources/META-INF/spring.factories`：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.example.autoconfigure.FormatAutoConfiguration
```

`mvn install` 后，任何 Boot 工程引入依赖即可 `@Autowired HelloFormatTemplate`——你自己实现了"加依赖就能用"。

### 5. 进阶：绑定配置 + IDE 提示

让用户能在 yml 里定制参数：

```java
@ConfigurationProperties(prefix = "example.hello.format")
public class HelloProperties {
    private String name;
    private Integer age;
    private Map<String, Object> info;
    // getter/setter 省略
}
```

```java
@Configuration
@EnableConfigurationProperties(HelloProperties.class)
public class HelloAutoConfiguration {
    @Bean
    public HelloFormatTemplate helloFormatTemplate(
            HelloProperties props, FormatProcessor processor) {
        return new HelloFormatTemplate(props, processor);
    }
}
```

再加两件套提升体验：

- 依赖 `spring-boot-configuration-processor`（optional）：编译期生成配置元数据；
- `META-INF/additional-spring-configuration-metadata.json`：补充描述与默认值，yml 里就有中文提示了：

```json
{
  "properties": [
    { "name": "example.hello.format.name", "type": "java.lang.String",
      "description": "账号信息", "defaultValue": "root" },
    { "name": "example.hello.format.age", "type": "java.lang.Integer",
      "description": "年龄", "defaultValue": 18 }
  ]
}
```

一个专业 starter 的完整拼图：**自动配置类 + 条件注解 + 属性绑定 + spring.factories 注册 + 配置提示**。

## 六、版本注记

本文源码基于 SpringBoot 2.x。2.7 起自动配置类的注册迁移到 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（一行一个类名，不再挤在 spring.factories 里），3.x 沿用新文件；但 **ImportSelector 选择 → 去重排除 → 条件过滤 → 导入容器**的主干逻辑完全一致，Initializer/Listener 也仍走 spring.factories。

## 七、小结

1. 自动装配 = **把 classpath 依赖里的 Bean 自动装进容器**，入口是 `@EnableAutoConfiguration` 的 `@Import(AutoConfigurationImportSelector)`；
2. **JDK SPI**：META-INF/services + ServiceLoader，读文件 → 反射实例化，懒加载但只能全量迭代；**Spring SPI**：spring.factories 按 key 取用，更灵活；
3. 核心流水线五步：**收集候选 → 去重 → 排除 → 条件过滤 → 广播事件**；
4. **条件注解是开关，元数据小抄是加速器**：不满足条件的配置类连类加载都省了；
5. `@ConditionalOnMissingBean` 体现"用户定义优先"，这是自动配置不霸道的原因；
6. 手写 starter 五件套：自动配置类、条件注解、属性绑定、SPI 注册、配置提示。

系列阅读：[Spring 容器启动流程](/posts/2026-12-17-spring-container-startup-flow/)讲 refresh 内部生产线，[SpringBoot 启动流程](/posts/2026-12-17-spring-boot-startup-flow/)讲 run 的十五步铺垫，本篇讲两者之间最关键的桥——**自动配置类是怎么被选中并送进 refresh 的**。三篇合读，SpringBoot 从 main 方法到 Bean 就绪的全链路就通了。
