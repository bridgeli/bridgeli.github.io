---
title: 内网应用通过公网域名上传文件到 MinIO 超时?一篇讲透 NAT 回环这个坑
author: Bridge Li
type: post
date: 2026-12-05T11:00:00+08:00
categories:
  - 运维
tags:
  - NAT 回环
  - Docker
  - MinIO
  - nginx
  - DNS
---

> 文中域名以 `example.com`、内网网段以 `192.168.1.x` 为例,阅读时替换成你自己的即可。

## 现象

先看一个很常见的架构:

- 一台公网 **NGINX 反向代理**,`minio.example.com`、`www.example.com` 等域名都指向它,由 NGINX 按域名转发到内网对应的服务器
- 内网**服务器 A**:跑业务应用(Docker 容器),需要往 MinIO 上传业务文件
- 内网**服务器 B**:跑 **MinIO 对象存储**
- NGINX 机器的内网 IP 是 `192.168.1.10`

用户从自己的电脑、手机访问 `www.example.com`、上传下载文件,一切正常。

问题出在这里:**A 上的应用通过 `minio.example.com` 往 MinIO 存文件时,不通**——请求一直卡到超时,应用日志里报 `Connection timed out`。

诡异的地方在于:

- 同一个域名,外网用户的浏览器访问完全正常
- A 用内网 IP 直接访问 MinIO(`http://192.168.1.22:9000`)也正常
- 偏偏 A 走域名就超时

更诡异的是,给 A 加一条 hosts 映射(Docker 容器里是 `--add-host`):

```
192.168.1.10  minio.example.com
```

立刻就通了。为什么?

## 快速确认你踩的是不是同一个坑

在"不通"的那台服务器上执行:

```bash
# 1. 看域名解析出来的 IP
getent hosts minio.example.com     # 或 ping -c1 minio.example.com

# 2. 直接 curl 试连
curl -v --connect-timeout 5 https://minio.example.com/
```

对照下表:

| 现象 | 结论 |
| --- | --- |
| 解析出的是**公网 IP**,curl **连接超时** | 就是本文的 NAT 回环问题,往下看 |
| 域名**根本解析不出来**(Unknown host) | 纯内部域名,没有公网 DNS 记录,解决方案同样适用 |
| 解析出公网 IP,但**连接被拒绝/重置** | 更可能是防火墙、安全组端口没放行,是另一个方向的问题 |

## 根本原因:NAT 回环(NAT Hairpinning)

一句话概括:**A 身在内网,访问的却是自家网关的公网 IP。**

两条链路对比:

```
外网用户上传文件(通):
  用户浏览器 → 公网 DNS 解析 minio.example.com → 公网 IP 1.2.3.4
            → 运营商路由到达网关 → 网关做 DNAT 端口映射
            → 内网 NGINX(192.168.1.10) → 转发给 MinIO(192.168.1.22) ✓

A 在内网上传文件(不通):
  A(容器) → 公网 DNS 解析 minio.example.com → 同样拿到公网 IP 1.2.3.4
          → 数据包发给网关
          → 网关需要把这个"来自内网、发往自己公网 IP"的包掉头转回内网的 NGINX
          → 这个动作叫 NAT 回环 / NAT Hairpinning
          → 大多数路由器、防火墙默认不支持或支持不完整 → 数据包被静默丢弃
          → 表现就是上传一直卡到超时 ✗
```

为什么网关不支持?传统的 NAT 端口映射规则默认处理的是"从 WAN 口进来"的流量。当网关收到一个从 LAN 口进来、目的地是自己公网 IP 的数据包时,很多设备的转换和转发逻辑覆盖不到这种情况,直接静默丢弃——所以你看到的是干等到超时,而不是明确的报错。还有一种"支持了一半"的情况:网关做了目的地址转换(DNAT),却没做源地址转换(SNAT),NGINX 的回包直接从内网"抄近路"回给 A,A 发现回包来源和自己发起连接的目标对不上,照样握不上手——表现同样是超时。

而加了 hosts 之后能通,是因为 **Linux 解析域名的顺序是先查 `/etc/hosts`、再查 DNS**。hosts 命中后,A 拿到的直接是 NGINX 的内网 IP `192.168.1.10`,上传流量全程走内网:A → NGINX → MinIO,完全绕开了"NAT 回环"这一步。

三个常见的顾虑其实都不是问题:

- **HTTPS 证书**:hosts 只改解析出来的 IP,不改域名。TLS 握手的 SNI 和请求的 `Host` 头依然是 `minio.example.com`,证书照常通过校验
- **MinIO 签名**:MinIO 走 AWS S3 的 SigV4 签名,请求签名和预签名 URL(presigned URL)都会把 **Host 头**算进签名内容。hosts 不改域名、不改 Host 头,所以签名校验不受任何影响。反过来这也提醒我们:**不能图省事把 endpoint 里的域名直接换成 NGINX 的裸 IP**——HTTPS 证书校验会先失败,NGINX 也没法再按域名路由;就算改走 HTTP,一旦转发时 Host 头被改写,SigV4 签名校验也会失败(直连 MinIO 内网地址是另一种思路,见下文)
- **NGINX 转发**:NGINX 是按 `Host` 头匹配 `server_name` 决定转给哪个后端的,和请求从公网来还是内网来无关

还有一个附带好处:文件上传下载的流量内网直连,不绕公网出口、不占公网带宽,大文件传输速度明显更快。

## 解决方案

### 方案一:hosts / --add-host 映射(最快,适合机器少、子域名固定)

**应用直接跑在宿主机上**的,追加一行即可:

```bash
echo "192.168.1.10 minio.example.com" >> /etc/hosts
```

**应用跑在 Docker 容器里(大多数情况)要注意:改宿主机的 /etc/hosts 没用**,容器里挂载的是容器自己的 hosts 文件。这里有两个坑:

坑 1:进容器 `echo >> /etc/hosts` **会丢失**。容器的 `/etc/hosts` 是 Docker 托管的文件,每次容器启动(包括 `docker restart`)都会根据容器配置重新生成,手动追加的内容会被覆盖。

正确姿势是创建容器时用 `--add-host`:

```bash
docker run -d \
  --add-host minio.example.com:192.168.1.10 \
  --add-host www.example.com:192.168.1.10 \
  your-image
```

坑 2:`--add-host` **只在创建容器时生效**。对已存在的容器执行 `docker restart` 不会应用新的映射,必须删掉重建:

```bash
docker rm -f my-app
# 重新 docker run,带上新的 --add-host
```

如果是用部署脚本,建议把映射抽成一个空格分隔的变量,方便维护:

```bash
DOCKER_EXTRA_HOSTS="minio.example.com:192.168.1.10 www.example.com:192.168.1.10"

# 脚本里拆分拼接成多个 --add-host 参数
host_args=()
for h in $DOCKER_EXTRA_HOSTS; do
  host_args+=(--add-host "$h")
done

docker run -d "${host_args[@]}" ...
```

### MinIO 场景的特殊思路:服务端 endpoint 直接配内网地址

如果你的应用**只在服务端上传下载文件**(不会把 MinIO 地址暴露给用户的浏览器),还有个更直接的思路:SDK 的 endpoint 直接配内网地址,比如 `http://192.168.1.22:9000`,彻底绕开域名解析这件事。

但注意两点:

- **用内网 endpoint 生成的预签名 URL,外网用户打不开**(浏览器解析不到也访问不了内网地址)。如果业务里既有"服务端直传"又有"生成链接给用户下载",就得维护内外两套 endpoint 配置,反而比 hosts 方案麻烦
- endpoint 换成 IP 后走不了 HTTPS 和域名校验,只适合纯内网信任环境

所以一般还是推荐:**endpoint 保持域名不变,用 hosts / --add-host 把域名指到内网**,内外网用户各走各的路。

### 方案二:内网 DNS 泛解析(最正规,适合机器多、服务多)

如果内网有 DNS 服务器(AD 域控、Bind、Pi-hole、RouterOS 等都行),加一条泛解析记录:

```
*.example.com   A   192.168.1.10
```

然后让服务器/容器把 DNS 指向它(容器加 `--dns 192.168.1.x`)。以后新加子域名,任何机器都不用改配置。

这就是标准的 **Split-horizon DNS(分离解析)**:同一个域名,外网用户解析到公网 IP,内网机器解析到内网 IP,两边各走各的最优路径。

### 方案三:自建 dnsmasq(没有现成 DNS 服务器时)

一条配置即可实现泛解析(假设 dnsmasq 跑在内网 IP 为 `192.168.1.20` 的机器上):

```bash
docker run -d --name dnsmasq --restart unless-stopped \
  --cap-add=NET_ADMIN \
  -p 192.168.1.20:53:53/udp \
  -p 192.168.1.20:53:53/tcp \
  4km3/dnsmasq \
  --address=/example.com/192.168.1.10 \
  --server=223.5.5.5 \
  --log-facility=-
```

- `--address=/example.com/192.168.1.10`:`example.com` 及其**所有层级子域名**(`minio.`、`www.`、`a.b.c.`)全部解析到内网 IP
- `--server=223.5.5.5`:其他域名转发给公共 DNS 正常解析
- 业务容器加 `--dns 192.168.1.20` 使用它(注意 dnsmasq 要绑定在宿主机真实 IP 上,容器里指不到 `127.0.0.1`)
- DNS 同时走 UDP 和 TCP:响应过大被截断时,客户端会用 TCP 重试,所以 53 端口两种协议都要映射;`--cap-add=NET_ADMIN` 是镜像官方文档要求的运行能力
- 镜像用 `4km3/dnsmasq`:老教程里常见的 `andyshinn/dnsmasq` 已于 2021 年停更,官方已迁移到该镜像,参数用法完全一致

用了它之后,`--add-host` 就可以退役了。

### 方案四:网关开启 NAT 回环(设备支持的话)

不少企业级网关/防火墙(pfSense、Ubiquiti、MikroTik、部分华硕固件等)有 **NAT Loopback / NAT Reflection / Hairpin NAT** 开关,打开后内网直接访问公网 IP 也能通。缺点是依赖设备支持,且流量要多绕一次网关(上传大文件会占用网关性能),通常作为补充手段。

## 怎么选

| 场景 | 推荐方案 |
| --- | --- |
| 一两台服务器、子域名就几个 | 方案一 hosts,五分钟解决 |
| 应用跑在 Docker 容器里 | 方案一 `--add-host`(记得删容器重建才生效) |
| 纯服务端上传下载,链接不给用户 | MinIO endpoint 直接配内网地址 |
| 内网机器多、服务多、经常加新域名 | 方案二 内网 DNS 泛解析 |
| 没有现成 DNS 服务器,又想要泛解析 | 方案三 dnsmasq |

## 总结

- **现象**:内网应用通过公网域名往 MinIO 存文件超时,外网访问正常,加 hosts 就好
- **根因**:域名解析到网关公网 IP,内网流量需要网关做 NAT 回环(hairpin NAT),而大多数网关默认不支持
- **快速解决**:hosts / Docker `--add-host`,把域名直接映射到内网反代的 IP,域名不变所以 HTTPS 证书和 SigV4 签名都不受影响
- **长期方案**:内网 DNS 泛解析(Split-horizon DNS),一次配置,处处生效
