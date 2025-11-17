#                                             <u>**Traefik**</u>

### 一、认识traefik

  1.1traefik简介

​      traefik是一个开源的边缘路由网关，他简单易用且功能全面。traefik原生支持多种集群，如kubernetes、Docker、Docker Swarm、AWS等等

![img](https://i-blog.csdnimg.cn/blog_migrate/5e47996b92638b3e5afb652cc98ce42a.png)

  1.2Traefik的核心能力及能力

​      Traefik是一个边缘路由器，他会拦截外部的请求并根据逻辑规则选择不同的操作方式，这些规则决定着这些请求该如何处理。Traefik提供自动发现能力，会实时检测服务，并更新路由规则。

![img](https://i-blog.csdnimg.cn/blog_migrate/d31d3c153470b6a687ff9d987c1ea98e.png)

  从上图可知，请求首先会连接到entrypoints，然后分析这些请求是否与定义的rules匹配，如果匹配，则会通过一些列的middlewares，再到对应的service上。

  核心组件：

​	1.Providers：是基础组件，Traefik的配置发现是通过它来实现的，它可以是协调器，容器引擎、云提供商或者键值存储。Trarfik通过查询Providers的API来查询路由的相关信息，一旦检测到变化，就会动态的更新路由。

​	2.Entrypoints：是Traefik的网络入口，它定义接收请求的接口，以及是否监听TCP或者UDP。

​	3.Routers：主要用于分析请求，并负责将这些请求连接到对应的服务上去，在这个过程中，Routers还可以使用Middlewares来更新这些请i去，比如在把请求转发到服务之前添加一些Headers。

​	4.Services：负责配置如何到达最终将处理传入请求的实际服务。

​	5.Middlewares：用来修改请求或者根据请求做出一些判断。

 在 `IngressRoute` 对象中我们定义了一些匹配规则，这些规则在 Traefik 中有如下定义方式：

![img](https://i-blog.csdnimg.cn/blog_migrate/b5fdcba8dc8fd41bbc7821edb23f6cb6.png)

`Traefik`除了使用自有证书外，还支持`Let's Encrypt`自动生成证书。

 	 要使用`Let's Encrypt`自动生成证书，需要使用`ACME`。需要在静态配置中定义 “证书解析器”，`Traefik`负责从`ACME`服务器中检索证书。然后，每个 "路由器 "被配置为启用TLS，并通过tls.certresolver配置选项与一个证书解析器关联。`Traefik`的`ACME`验证方式主要有以下三种：

- tlsChallenge
- httpChallenge
- dnsChallenge

​	  如果使用tlsChallenge，则要求Let's Encrypt到 Traefik 443 端口必须是可达的。如果使用httpChallenge，则要求Let's Encrypt到 Traefik 80端口必须是可达的。如果使用dnsChallenge，则需要对应的providers。

tls：修改文件添加coolops

```
......
deployment:
  initContainers:
    - name: volume-permissions
      image: busybox:1.31.1
      command: ["sh", "-c", "chmod -Rv 600 /data/*"]
      volumeMounts:
        - name: data
          mountPath: /data
additionalArguments:
  - "--serversTransport.insecureSkipVerify=true"
  - "--api.insecure=true"
  - "--api.dashboard=true"
  - "--certificatesresolvers.coolops.acme.email=coolops@163.com"
  - "--certificatesresolvers.coolops.acme.storage=/data/acme.json"
  - "--certificatesresolvers.coolops.acme.tlschallenge=true"


```

```
# cat ingressrouteautotls.yaml
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: whoami-route-auto-tls
spec:
  entryPoints:
  - websecure
  routes:
  - match: Host(`whoami3.coolops.cn`)
    kind: Rule
    services:
      - name: whoami
        port: 80 
  tls:
    certResolver: coolops


```

结果：

![img](https://i-blog.csdnimg.cn/blog_migrate/3d273abc1d46f4f0e462d5ee4040be41.png)

```
......
deployment:
  initContainers:
    - name: volume-permissions
      image: busybox:1.31.1
      command: ["sh", "-c", "chmod -Rv 600 /data/*"]
      volumeMounts:
        - name: data
          mountPath: /data
additionalArguments:
  - "--serversTransport.insecureSkipVerify=true"
  - "--api.insecure=true"
  - "--api.dashboard=true"
  - "--certificatesresolvers.coolops.acme.email=coolops@163.com"
  - "--certificatesresolvers.coolops.acme.storage=/data/acme.json"
  - "--certificatesresolvers.coolops.acme.httpchallenge=true"
  - "--certificatesresolvers.coolops.acme.httpchallenge.entrypoint=web"



```

```
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: whoami-route-auto-tls-http
spec:
  entryPoints:
  - websecure
  routes:
  - match: Host(`whoami4.coolops.cn`)
    kind: Rule
    services:
      - name: whoami
        port: 80
  tls:
    certResolver: coolops
```

dns

```
$ kubectl create secret generic traefik-alidns --from-literal=ALICLOUD_ACCESS_KEY=<aliyun ak> --from-literal=ALICLOUD_SECRET_KEY=<aliyun sk>--from-literal=ALICLOUD_REGION_ID=cn-beijing -n traefik-ingress


```

```
......
additionalArguments:
  - "--serversTransport.insecureSkipVerify=true"
  - "--api.insecure=true"
  - "--api.dashboard=true"
  - "--certificatesresolvers.coolops.acme.email=coolops@163.com"
  - "--certificatesresolvers.coolops.acme.storage=/data/acme.json"
  - "--certificatesresolvers.coolops.acme.dnschallenge=true"
  - "--certificatesResolvers.coolops.acme.dnsChallenge.provider=alidns"
envFrom:
  - secretRef: 
      name: traefik-alidns


```

```
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: whoami-route-auto-tls-dns
spec:
  entryPoints:
  - websecure
  routes:
  - match: Host(`whoami6.coolops.cn`)
    kind: Rule
    services:
      - name: whoami
        port: 80 
  tls:
    certResolver: coolops 
    domains:
    - main: "*.coolops.cn"
```

镜像复制：

```
#除了灰度发布之外，Traefik 2.0 还引入了流量镜像服务，是一种可以将流入流量复制并同时将其发送给其他服务的方法，
#镜像服务可以获得给定百分比的请求同时也会忽略这部分请求的响应。(这个功能还是比较好用的，用于测试场景,bug定位)
```

## Gateway

  Gateway API 是 Kubernetes 中的一个 API 资源集合，包括 GatewayClass、Gateway、HTTPRoute、TCPRoute、Service 等，这些资源共同为各种网络用例构建模型。

#### 面向角色设计

​	Gateway API 通过对 Kubernetes 服务网络进行面向角色的设计来实现这一目标，平衡了灵活性和集中控制。它允许共享的网络基础设施（硬件负载均衡器、云网络、集群托管的代理等）被许多不同的团队使用，所有这些都受到集群运维设置的各种策略和约束。下面的例子显示了是如何在实践中运行的。

![img](https://i-blog.csdnimg.cn/direct/77bfe7ef8b1d4cc2a61beaca10bb13c0.png)

​	一个集群运维人员创建了一个基于 GatewayClass 的 Gateway 资源，这个 Gateway 部署或配置了它所代表的基础网络资源，集群运维和特定的团队必须沟通什么可以附加到这个 Gateway 上来暴露他们的应用。集中的策略，如 TLS，可以由集群运维在 Gateway 上强制执行，同时，Store 和 Site 应用在他们自己的命名空间中运行，但将他们的路由附加到相同的共享网关上，允许他们独立控制他们的路由逻辑。

​	这种关注点分离的设计可以使不同的团队能够管理他们自己的流量，同时将集中的策略和控制留给集群运维。
​        在整个 Gateway API 中涉及到3个角色：基础设施提供商、集群管理员、应用开发人员，在某些场景下可能还会涉及到应用管理员等角色。Gateway API 中定义了3种主要的资源模型：GatewayClass、Gateway、Route。

​	GatewayClass 定义了一组共享相同配置和动作的网关。每个GatewayClass 由一个控制器处理，是一个集群范围的资源，必须至少有一个 GatewayClass 被定义。这与 Ingress 的 IngressClass 类似，在 Ingress v1beta1 版本中，与 GatewayClass 类似的是 ingress-class 注解，而在Ingress V1 版本中，最接近的就是 IngressClass 资源对象。

​	Gateway 网关描述了如何将流量转化为集群内的服务，也就是说，它定义了一个请求，要求将流量从不了解 Kubernetes 的地方转换到集群内的服务。例如，由云端负载均衡器、集群内代理或外部硬件负载均衡器发送到 Kubernetes 服务的流量。

​	它定义了对特定负载均衡器配置的请求，该配置实现了 GatewayClass 的配置和行为规范，该资源可以由管理员直接创建，也可以由处理 GatewayClass 的控制器创建。

​	Gateway 可以附加到一个或多个路由引用上，这些路由引用的作用是将流量的一个子集导向特定的服务。

​	路由资源定义了特定的规则，用于将请求从网关映射到 Kubernetes 服务。

​	从 v1alpha2 版本开始，API 中包含四种 Route 路由资源类型，对于其他未定义的协议，鼓励采用特定实现的自定义路由类型，当然未来也可能会添加新的路由类型。

​	HTTPRoute 适用于 HTTP 或 HTTPS 连接，适用于我们想要检查 [HTTP 请求](https://so.csdn.net/so/search?q=HTTP 请求&spm=1001.2101.3001.7020)并使用 HTTP 请求进行路由或修改的场景，比如使用 HTTP Headers 头进行路由，或在请求过程中对它们进行修改。

​	TLSRoute 用于 TLS 连接，通过 SNI 进行区分，它适用于希望使用 SNI 作为主要路由方法的地方，并且对 HTTP 等更高级别协议的属性不感兴趣，连接的字节流不经任何检查就被代理到后端。

​	TCPRoute（和UDPRoute）旨在用于将一个或多个端口映射到单个后端。在这种情况下，没有可以用来选择同一端口的不同后端的判别器，所以每个 TCPRoute 在监听器上需要一个不同的端口。你可以使用 TLS，在这种情况下，未加密的字节流会被传递到后端，当然也可以不使用 TLS，这样加密的字节流将传递到后端。
![img](https://i-blog.csdnimg.cn/direct/fb37181d869c43ba871cc1617d1a2676.png)

使用反向代理实现的网关的典型客户端/网关 API 请求流程如下所示：

1.客户端向 http://foo.example.com 发出请求
2.DNS 将域名解析为 Gateway 网关地址
3.反向代理在监听器上接收请求，并使用 Host Header 来匹配HTTPRoute
4.(可选)反向代理可以根据 HTTPRoute 的匹配规则进行路由
5.(可选)反向代理可以根据 HTTPRoute 的过滤规则修改请求，即添加或删除 headers
6.最后，反向代理根据 HTTPRoute 的 forwardTo 规则，将请求转发给集群中的一个或多个对象，即服务。
