Kube-OVN 利用了 OVN/OVS 提供的网络虚拟化和编排能力，将 SDN 的能力引入到 Kubernetes 中。

## 网络拓扑

Kube-OVN 引入了多租户 VPC 级别的网络概念，用户可以在 K8s 中创建属于自己租户的完整网络并和其他租户隔离。每个租户可以创建属于自己的 VPC，Subnet，NAT 网关，EIP，负载均衡器，路由和安全组等网络基础设施。由于使用了 VPC 级别的强隔离，不通租户的网络地址空间可以重叠，并且跨租户之间无法直接通过 VPC 内地址进行通信。租户之间通信需要通过 LB 或 EIP 方式进行。

![VPC-拓扑](https://user-images.githubusercontent.com/1189736/155272627-ce53809b-c9a6-4d0b-bdee-906dc9c73e7c.png)


## VPC 实现

## 自定义路由实现

## 子网实现

## NAT Gateway/ EIP/ LB 实现