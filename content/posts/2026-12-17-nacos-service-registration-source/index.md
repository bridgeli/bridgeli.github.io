---
title: Nacos 源码剖析（一）：环境搭建与服务注册全链路
author: Bridge Li
type: post
date: 2026-12-17T22:16:00+08:00
categories:
  - 微服务
tags:
  - Nacos
  - SpringCloudAlibaba
  - 注册中心
  - 源码分析
---

> 本文写给谁看：用过 Nacos 做注册中心、但说不清"服务是怎么注册上去、存在哪"的微服务开发者。
> 读完你能收获：搭好可断点调试的 Nacos 服务端源码环境（2.2.3）+ Provider/Consumer 客户端环境；沿着 spring.factories 自动装配 → NacosServiceRegistry → NamingProxy → HTTP 接口 → 服务端 InstanceController → 事件通知 → publisherIndexes 这条完整链路，把服务注册的客户端与服务端源码一次走通。

*本文根据马士兵教育（mashibing.com）《Nacos 源码剖析》课程课件整理。课件环境：Nacos 服务端 2.2.3 + Spring Cloud Alibaba 2021.1 + Spring Cloud 2020.0.1 + Spring Boot 2.4.2。课件中"心跳服务原理、注册服务健康检测、服务消费订阅原理"三节只有标题没有内容，本文只整理已成文的服务注册部分，其余留待后续。*

## 一、环境准备：源码级调试环境

### 1.1 服务端：下载源码并本地编译

为了方便断点调试，不用官方发行包，而是直接拉服务端源码本地编译启动。源码地址：<https://github.com/alibaba/nacos/tree/2.2.3>

下载后解压到**非中文目录**：

![下载 Nacos 2.2.3 源码](nacos-github-source-download.png)

在官方文档中找到对应的编译命令：

![官方编译命令说明](nacos-build-command-doc.png)

进入源码目录执行 Maven 编译（跳过测试）：

```bash
mvn -Prelease-nacos -Dmaven.test.skip=true clean install -U
```

![编译成功](maven-build-success.png)

### 1.2 启动 Nacos 服务

编译成功后用 IDEA 打开源码，找到 `nacos-console` 模块的启动类 `com.alibaba.nacos.Nacos`：

![nacos-console 启动类](idea-nacos-console-main.png)

第一次启动会报错——默认是集群模式，本地调试需要加 VM 参数指定**单机模式**：

```text
-Dnacos.standalone=true
```

![设置单机启动模式](standalone-vm-option.png)

再次启动成功，访问控制台（默认 8848 端口），后面的服务注册与发现都指向这个本地服务：

![Nacos 控制台启动成功](nacos-console-started.png)

### 1.3 服务提供者

沿用应用课程的案例工程，版本组合（三者有严格对应关系，不要随意混搭）：

- Spring Cloud Alibaba：2021.1
- Spring Cloud：2020.0.1
- Spring Boot：2.4.2

配置如下：

```yaml
server:
  port: 9001

spring:
  application:
    name: nacos-provider
  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848

management:
  endpoints:
    web:
      exposure:
        include: '*'
```

*勘误三处：① 原课件写的是 `spring.cloud.discovery.server-addr`，少了 `nacos` 一层，这样配置不会生效，正确前缀是 `spring.cloud.nacos.discovery`；② `include:'*'` 冒号后缺空格且引号紧贴，不是合法 YAML，应为 `include: '*'`（endpoint 也应为复数 `endpoints`）；③ 原文"注册到 Nacos 配置中心"表述有误——服务注册进的是**注册中心**（Naming 模块），配置中心（Config 模块）是另一套功能。*

启动后服务正常出现在 Nacos 服务列表中：

![Provider 注册成功](provider-registered.png)

### 1.4 服务消费者

版本与 Provider 相同，配置：

```yaml
server:
  port: 9101
spring:
  application:
    name: nacos-consumer
  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848

management:
  endpoints:
    web:
      exposure:
        include: '*'

service-url:
  nacos-user-service: http://nacos-provider
```

启动类中给 RestTemplate 加上 `@LoadBalanced`，让它具备"按服务名调用"的能力：

```java
@EnableDiscoveryClient
@SpringBootApplication
public class NacosConsumer9101Application {

    public static void main(String[] args) {
        SpringApplication.run(NacosConsumer9101Application.class, args);
    }

    @Bean
    @LoadBalanced
    public RestTemplate restTemplate(){
        return new RestTemplate();
    }
}
```

*版本说明：原课件称这是"Ribbon 的配置"。Spring Cloud 2020.0 起已移除 Netflix Ribbon，`@LoadBalanced` 背后的负载均衡实现是 Spring Cloud LoadBalancer。注解用法不变，但别再按 Ribbon 去找源码了。*

控制器里用服务名发起调用：

```java
@RestController
public class UserController {

    @Value("${service-url.nacos-user-service}")
    private String serverURL;

    @Autowired
    private RestTemplate restTemplate;

    @GetMapping("/helloConsumer")
    public String helloProvider(){
        System.out.println("------消费者接口执行了-----");
        // 通过 RestTemplate 实现服务的发现和调用
        return restTemplate.getForObject(serverURL + "/hello", String.class);
    }
}
```

消费者自己也会先注册到 Nacos：

![Consumer 注册成功](consumer-registered.png)

然后访问 `/helloConsumer`，完成消费者 → 提供者的调用：

![消费者调用提供者成功](consumer-call-success.png)

### 1.5 配置中心（可选）

配置中心案例沿用应用课程代码，版本相同，额外引入依赖即可（课件附件提供案例代码）：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

## 二、注册中心全景：三个角色

服务注册这块涉及三个角色：**客户端-服务提供者、Nacos 服务端、客户端-消费者**，注册与订阅都是客户端与服务端之间的交互：

![注册中心三个角色](registry-three-roles.png)

本文聚焦左边这条链路：提供者如何把自己注册到服务端、服务端把注册信息存到了哪。

## 三、客户端源码：服务注册的发起链路

### 3.1 入口：从 spring.factories 找到自动装配类

一切的起点在 `spring-cloud-starter-alibaba-nacos-discovery:2021.1` 的 `spring.factories`——Spring Boot 自动装配机制（原理见[自动装配篇](/posts/2026-12-17-spring-boot-auto-configuration/)）会加载其中声明的 `NacosServiceRegistryAutoConfiguration`：

![spring.factories 中的自动装配类](spring-factories-autoconfig.png)

这个配置类里注入了核心角色 `NacosServiceRegistry`：

```java
@Bean
public NacosServiceRegistry nacosServiceRegistry(NacosDiscoveryProperties nacosDiscoveryProperties) {
    // NacosServiceRegistry 对象会完成服务提供者服务的注册功能
    return new NacosServiceRegistry(nacosDiscoveryProperties);
}
```

### 3.2 NacosServiceRegistry.register()

注册的核心方法：

```java
public void register(Registration registration) {
    if (StringUtils.isEmpty(registration.getServiceId())) {
        log.warn("No service to register for nacos client...");
    } else {
        // 获取需要注册的服务的相关信息
        NamingService namingService = this.namingService();
        String serviceId = registration.getServiceId();
        String group = this.nacosDiscoveryProperties.getGroup();
        // 完成需要注册实例对象的封装
        Instance instance = this.getNacosInstanceFromRegistration(registration);
        try {
            namingService.registerInstance(serviceId, group, instance);
            log.info("nacos registry, {} {} {}:{} register finished", ...);
        } catch (Exception var7) {
            log.error("nacos registry, {} register failed...{},", ...);
            ReflectionUtils.rethrowRuntimeException(var7);
        }
    }
}
```

先看实例对象是怎么封装的——`getNacosInstanceFromRegistration` 把 Spring Cloud 的 Registration 转成 Nacos 的 Instance：

```java
private Instance getNacosInstanceFromRegistration(Registration registration) {
    Instance instance = new Instance();
    instance.setIp(registration.getHost());       // IP
    instance.setPort(registration.getPort());     // 端口
    instance.setWeight((double) this.nacosDiscoveryProperties.getWeight()); // 权重
    instance.setClusterName(this.nacosDiscoveryProperties.getClusterName()); // 集群名称
    instance.setEnabled(this.nacosDiscoveryProperties.isInstanceEnabled()); // 是否启用
    instance.setMetadata(registration.getMetadata()); // 元数据
    instance.setEphemeral(this.nacosDiscoveryProperties.isEphemeral()); // 是否临时实例
    return instance;
}
```

其中 `ephemeral`（临时/持久实例）是后面所有分支逻辑的关键开关，默认 true。

### 3.3 registerInstance()：临时实例先挂心跳

`namingService.registerInstance(...)` 的实现：

```java
@Override
public void registerInstance(String serviceName, String groupName, Instance instance) throws NacosException {
    // 检测实例是否合法
    NamingUtils.checkInstanceIsLegal(instance);
    // groupName@@serviceName 用 @@ 拼接成完整服务名
    String groupedServiceName = NamingUtils.getGroupedName(serviceName, groupName);
    // 如果是临时实例
    if (instance.isEphemeral()) {
        // 构建心跳信息对象
        BeatInfo beatInfo = beatReactor.buildBeatInfo(groupedServiceName, instance);
        // 开启定期发送心跳的定时任务
        beatReactor.addBeatInfo(groupedServiceName, beatInfo);
    }
    // 通过代理对象注册服务
    serverProxy.registerService(groupedServiceName, groupName, instance);
}
```

这里能看到临时实例与持久实例的第一个差异：**临时实例注册前先在客户端挂上心跳定时任务**（BeatReactor），靠客户端主动上报心跳证明自己活着；持久实例则不发心跳，由服务端主动探测。

### 3.4 serverProxy.registerService()：拼装参数，发 HTTP 请求

`NamingProxy.registerService` 把注册信息组装成参数表：

```java
public void registerService(String serviceName, String groupName, Instance instance) throws NacosException {
    NAMING_LOGGER.info("[REGISTER-SERVICE] {} registering service {} with instance: {}",
            namespaceId, serviceName, instance);
    // 1. 注册到哪：namespaceId + serviceName + groupName 三者定位
    // 2. 注册什么：ip、port、weight 等实例信息
    final Map<String, String> params = new HashMap<String, String>(16);
    params.put(CommonParams.NAMESPACE_ID, namespaceId);
    params.put(CommonParams.SERVICE_NAME, serviceName);
    params.put(CommonParams.GROUP_NAME, groupName);
    params.put(CommonParams.CLUSTER_NAME, instance.getClusterName());
    params.put("ip", instance.getIp());
    params.put("port", String.valueOf(instance.getPort()));
    params.put("weight", String.valueOf(instance.getWeight()));
    params.put("enable", String.valueOf(instance.isEnabled()));
    params.put("healthy", String.valueOf(instance.isHealthy()));
    params.put("ephemeral", String.valueOf(instance.isEphemeral()));
    params.put("metadata", JacksonUtils.toJson(instance.getMetadata()));
    // 服务端接收注册的接口：/nacos/v1/ns/instance，POST 提交
    reqApi(UtilAndComs.nacosUrlInstance, params, HttpMethod.POST);
}
```

接口地址常量 `UtilAndComs.nacosUrlInstance` 的值：

![注册接口地址 /nacos/v1/ns/instance](instance-api-constant.png)

继续跟踪 `reqApi`，就是具体的 HTTP 请求发送（含服务端地址选择与重试），可自行断点跟读：

![reqApi 发送 HTTP 请求](reqapi-http-request.png)

**客户端链路小结**：

```text
spring.factories
  → NacosServiceRegistryAutoConfiguration（注入 NacosServiceRegistry）
    → register(Registration)
      → getNacosInstanceFromRegistration（封装 Instance，ephemeral 开关）
      → NamingService.registerInstance
        → 临时实例：BeatReactor 挂心跳定时任务
        → NamingProxy.registerService（拼参数）
          → reqApi：POST /nacos/v1/ns/instance
```

*版本说明：这条 HTTP（v1 OpenAPI）链路对应的是 nacos-client 1.x——Spring Cloud Alibaba 2021.1 内置的正是 nacos-client 1.4.1。若客户端升到 nacos-client 2.x，临时实例的注册/心跳会改走 **gRPC 长连接**（NamingGrpcClientProxy），不再是这套 HTTP + BeatReactor 代码；服务端 2.2.3 两种协议都兼容（v1 HTTP 接口保留，另增 gRPC 端口 9848/9849）。读源码前先确认自己项目里 nacos-client 的实际版本，否则会找不到调用链。*

## 四、服务端源码：注册请求的处理与存储

### 4.1 入口：InstanceController.register

客户端 POST `/nacos/v1/ns/instance`，服务端对应的处理方法在 `nacos-naming` 模块的 `InstanceController` 中：

![InstanceController 的 register 方法](instance-controller-register.png)

这个方法先获取客户端提交的 `namespaceId`、`serviceName`，校验服务名格式（`groupName@@serviceName`，与客户端的拼接逻辑对应），再把请求参数封装成 `Instance` 对象，最后交给：

```java
getInstanceOperator().registerInstance(namespaceId, serviceName, instance);
```

具体的注册功能与客户端健康检测的入口都在这里。

### 4.2 registerInstance：定位 Client 与 Service

```java
@Override
public void registerInstance(String namespaceId, String serviceName, Instance instance) throws NacosException {
    // 检测 instance 的合法性
    NamingUtils.checkInstanceIsLegal(instance);
    // 实例类型：临时 or 持久
    boolean ephemeral = instance.isEphemeral();
    // 客户端 Id：address + '#' + ephemeral
    String clientId = IpPortBasedClient.getClientId(instance.toInetAddr(), ephemeral);
    // 为该客户端创建健康检测相关的定时任务（不存在时）
    createIpPortClientIfAbsent(clientId);
    // Service 就是要注册到的目标服务
    Service service = getService(namespaceId, serviceName, ephemeral);
    clientOperationService.registerInstance(service, instance, clientId);
}
```

两个值得留意的点：

- Nacos 2.x 服务端抽象出了 **Client 模型**：每个"ip:port#ephemeral"对应一个 Client，注册信息挂在 Client 上，`createIpPortClientIfAbsent` 同时安排了后续的健康检测（课件后续章节的主题）；
- `clientOperationService` 是个代理，按实例类型选择实现。

### 4.3 临时/持久实例的分流

`ClientOperationServiceProxy` 中的选择逻辑：

```java
private ClientOperationService chooseClientOperationService(final Instance instance) {
    return instance.isEphemeral() ? ephemeralClientOperationService : persistentClientOperationService;
}
```

临时实例走 `EphemeralClientOperationServiceImpl`（基于 Distro 协议、内存态）；持久实例走 PersistentClientOperationServiceImpl（基于 Raft 协议、可落盘）。先看临时实例的实现：

```java
@Override
public void registerInstance(Service service, Instance instance, String clientId) throws NacosException {
    NamingUtils.checkInstanceIsLegal(instance);
    // 获取全局唯一的 Service 单例
    Service singleton = ServiceManager.getInstance().getSingleton(service);
    if (!singleton.isEphemeral()) {
        throw new NacosRuntimeException(NacosException.INVALID_PARAM,
                String.format("Current service %s is persistent service, can't register ephemeral instance.",
                        singleton.getGroupedServiceName()));
    }
    Client client = clientManager.getClient(clientId);
    if (!clientIsLegal(client, clientId)) {
        return;
    }
    // 封装注册信息，挂到 Client 上
    InstancePublishInfo instanceInfo = getPublishInfo(instance);
    client.addServiceInstance(singleton, instanceInfo);
    client.setLastUpdatedTime();
    client.recalculateRevision();
    // 发布客户端注册事件
    NotifyCenter.publishEvent(new ClientOperationEvent.ClientRegisterServiceEvent(singleton, clientId));
    NotifyCenter.publishEvent(new MetadataEvent.InstanceMetadataEvent(singleton, instanceInfo.getMetadataId(), false));
}
```

注意这里的校验：**同一个服务名下临时/持久实例不能混注册**，持久服务下注册临时实例会直接抛异常。

到这里注册信息已经挂在了 Client 对象上，但"服务 → 有哪些实例"的索引还没建立——接下来靠**事件机制**解耦完成。

### 4.4 事件驱动：ClientServiceIndexesManager 建立索引

`NotifyCenter.publishEvent` 发布的 `ClientRegisterServiceEvent` 由 `ClientServiceIndexesManager` 订阅处理：

```java
@Override
public void onEvent(Event event) {
    if (event instanceof ClientEvent.ClientDisconnectEvent) {
        handleClientDisconnect((ClientEvent.ClientDisconnectEvent) event);
    } else if (event instanceof ClientOperationEvent) {
        handleClientOperation((ClientOperationEvent) event);
    }
}
```

`handleClientOperation` 按事件类型分发，注册/注销/订阅/取消订阅四种操作对应四个索引维护方法：

```java
private void handleClientOperation(ClientOperationEvent event) {
    Service service = event.getService();
    String clientId = event.getClientId();
    if (event instanceof ClientOperationEvent.ClientRegisterServiceEvent) {
        addPublisherIndexes(service, clientId);       // 注册
    } else if (event instanceof ClientOperationEvent.ClientDeregisterServiceEvent) {
        removePublisherIndexes(service, clientId);    // 注销
    } else if (event instanceof ClientOperationEvent.ClientSubscribeServiceEvent) {
        addSubscriberIndexes(service, clientId);      // 订阅
    } else if (event instanceof ClientOperationEvent.ClientUnsubscribeServiceEvent) {
        removeSubscriberIndexes(service, clientId);   // 取消订阅
    }
}
```

`addPublisherIndexes` 就是注册信息的最终归宿：

```java
// 服务 → 发布者 clientId 集合 的索引
private final ConcurrentMap<Service, Set<String>> publisherIndexes = new ConcurrentHashMap<>();

private void addPublisherIndexes(Service service, String clientId) {
    publisherIndexes.computeIfAbsent(service, key -> new ConcurrentHashSet<>());
    publisherIndexes.get(service).add(clientId);
    // 再发布一个"服务变更"事件
    NotifyCenter.publishEvent(new ServiceEvent.ServiceChangedEvent(service, true));
}
```

**结论：服务注册信息保存在服务端内存的 `publisherIndexes`（ConcurrentMap<Service, Set<String>>）中**，实例明细挂在各自的 Client 对象上。随后发布的 `ServiceChangedEvent` 会把变更串联到推送、集群同步等其他模块——这也是后续订阅推送章节的起点。

**服务端链路小结**：

```text
POST /nacos/v1/ns/instance
  → InstanceController.register（解析参数、封装 Instance）
    → registerInstance（定位 clientId 与 Service、安排健康检测）
      → ClientOperationServiceProxy（临时/持久分流）
        → EphemeralClientOperationServiceImpl
          → client.addServiceInstance（实例挂到 Client）
          → NotifyCenter 发布 ClientRegisterServiceEvent
            → ClientServiceIndexesManager.addPublisherIndexes
              → publisherIndexes 建立服务索引
              → 发布 ServiceChangedEvent（串联推送/同步模块）
```

## 五、走完全链路的几个要点

1. **两套命名体系**：Spring Cloud 侧是 Registration/ServiceInstance，Nacos 侧是 Instance/Service，转换点在 `getNacosInstanceFromRegistration`；服务定位靠 namespace + group + service 三级，完整服务名格式 `group@@service`。
2. **ephemeral 是贯穿全链路的开关**：客户端决定发不发心跳，服务端决定走 Distro 还是 Raft、内存态还是持久化，且同一服务下两种实例不能混用。
3. **注册的本质是内存索引**：`publisherIndexes` 这个 ConcurrentHashMap 就是"服务有哪些提供者"的答案，Client 模型持有实例明细。
4. **事件驱动解耦**：注册动作本身只挂数据 + 发事件，索引建立、变更推送、集群同步都通过 NotifyCenter 的事件订阅串起来——读 Nacos 源码时抓住"事件发布 → 找订阅者"这条线索，比顺着方法调用栈跟更高效。
5. **版本先行**：client 1.x 走 HTTP + 心跳（本文链路），client 2.x 走 gRPC 长连接；服务端 2.x 兼容两者。断点跟不进去时，先查版本再看代码。

## 小结

- 环境：服务端源码 `mvn -Prelease-nacos -Dmaven.test.skip=true clean install -U` 编译，IDEA 启动 nacos-console 加 `-Dnacos.standalone=true`；客户端 SCA 2021.1 + SC 2020.0.1 + Boot 2.4.2；
- 客户端注册链路：自动装配 → NacosServiceRegistry.register → 封装 Instance → 临时实例挂心跳 → NamingProxy 拼参数 → POST /nacos/v1/ns/instance；
- 服务端处理链路：InstanceController → Client 定位 → 临时/持久分流 → 实例挂 Client → 事件 → publisherIndexes 内存索引 → ServiceChangedEvent；
- 课件中"心跳服务原理、注册服务健康检测、服务消费订阅原理"三节尚未成文，正好对应本文留下的三个线头：BeatReactor 的心跳任务、createIpPortClientIfAbsent 的健康检测、ServiceChangedEvent 之后的订阅推送，留待后续笔记展开。

自动装配入口不熟悉的同学，建议先读[Spring Boot 自动装配原理](/posts/2026-12-17-spring-boot-auto-configuration/)与[run 方法源码分析](/posts/2026-12-17-spring-boot-run-source-analysis/)，再回来跟这条链路会顺畅很多。
