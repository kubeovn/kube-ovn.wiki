欢迎关注 Kube-OVN！
在这里我们将会收集 Kube-OVN 的使用教程，故障排查及其他相关资源。

微信用户扫码加交流群

![Image of wechat](https://raw.githubusercontent.com/kubeovn/kube-ovn/master/docs/wechat.png)

# 视频教程
[1.0发布网络研讨会](https://v.qq.com/x/page/j30739dja79.html)

[基本架构和安装](https://v.qq.com/x/page/v0936t47r1u.html)

[子网和固定IP的使用](https://v.qq.com/x/page/y09409nj75d.html)

[网络安全：ACL，QoS 和流量镜像](https://v.qq.com/x/page/j0944q31h8n.html)

[监控，故障排查及周边工具](https://v.qq.com/x/page/j0947rsjzew.html)
# 使用教程

***
* 安装
    * [准备工作](https://github.com/kubeovn/kube-ovn/wiki/%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
    * [一键安装](https://github.com/kubeovn/kube-ovn/wiki/%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85)
    * [手动安装](https://github.com/kubeovn/kube-ovn/wiki/%E6%89%8B%E5%8A%A8%E5%AE%89%E8%A3%85)
    * [Windows 支持](https://github.com/kubeovn/kube-ovn/wiki/Windows-%E6%94%AF%E6%8C%81)
    * [Underlay 网络支持](https://github.com/kubeovn/kube-ovn/wiki/Underlay-%E7%BD%91%E7%BB%9C%E6%94%AF%E6%8C%81)
    * [高可用安装](https://github.com/kubeovn/kube-ovn/wiki/%E9%AB%98%E5%8F%AF%E7%94%A8%E5%AE%89%E8%A3%85)
    * [配置内置网络](https://github.com/kubeovn/kube-ovn/wiki/%E9%85%8D%E7%BD%AE%E5%86%85%E7%BD%AE%E7%BD%91%E7%BB%9C)
    * [选择主机网卡，MTU 以及流量镜像](https://github.com/kubeovn/kube-ovn/wiki/%E9%80%89%E6%8B%A9%E4%B8%BB%E6%9C%BA%E7%BD%91%E5%8D%A1,-MTU-%E4%BB%A5%E5%8F%8A%E6%B5%81%E9%87%8F%E9%95%9C%E5%83%8F)
    * [卸载](https://github.com/kubeovn/kube-ovn/wiki/%E5%8D%B8%E8%BD%BD)
* 子网
    * [默认子网](https://github.com/kubeovn/kube-ovn/wiki/%E9%BB%98%E8%AE%A4%E5%AD%90%E7%BD%91)
    * [Node 子网](https://github.com/kubeovn/kube-ovn/wiki/Node-%E5%AD%90%E7%BD%91)
    * [自定义子网](https://github.com/kubeovn/kube-ovn/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E5%AD%90%E7%BD%91)
    * [子网访问控制](https://github.com/kubeovn/kube-ovn/wiki/%E5%AD%90%E7%BD%91%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6)
    * [出网网关设置](https://github.com/kubeovn/kube-ovn/wiki/%E5%87%BA%E7%BD%91%E7%BD%91%E5%85%B3%E8%AE%BE%E7%BD%AE)
    * [集中式子网网关NAT模式指定出网IP](https://github.com/kubeovn/kube-ovn/wiki/%E9%9B%86%E4%B8%AD%E5%BC%8F%E5%AD%90%E7%BD%91%E7%BD%91%E5%85%B3NAT%E6%A8%A1%E5%BC%8F%E6%8C%87%E5%AE%9A%E5%87%BA%E7%BD%91IP)
    * [Pod IP 直接对外暴露](https://github.com/kubeovn/kube-ovn/wiki/Pod-IP-%E7%9B%B4%E6%8E%A5%E5%AF%B9%E5%A4%96%E6%9A%B4%E9%9C%B2)
    * [多网卡支持](https://github.com/kubeovn/kube-ovn/wiki/%E5%A4%9A%E7%BD%91%E5%8D%A1%E6%94%AF%E6%8C%81)
    * [IPv6 子网](https://github.com/kubeovn/kube-ovn/wiki/IPv6-%E5%AD%90%E7%BD%91)
    * [Pod 绑定子网](https://github.com/kubeovn/kube-ovn/wiki/Pod-%E7%BB%91%E5%AE%9A-Subnet)
    * [双栈适配](https://github.com/kubeovn/kube-ovn/wiki/%E5%8F%8C%E6%A0%88%E9%80%82%E9%85%8D)
    * [VPC 使用](https://github.com/kubeovn/kube-ovn/wiki/%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89-VPC)
    * [join子网CIDR修改](https://github.com/kubeovn/kube-ovn/wiki/kube-ovn-join%E5%AD%90%E7%BD%91CIDR%E4%BF%AE%E6%94%B9)
    * [默认VPC配置vpc-nat-gw网关](https://github.com/kubeovn/kube-ovn/wiki/%E9%BB%98%E8%AE%A4Vpc%E9%85%8D%E7%BD%AEvpc-nat-gw%E7%BD%91%E5%85%B3)
    * [默认VPC暴露CoreDNS服务](https://github.com/kubeovn/kube-ovn/wiki/%E9%BB%98%E8%AE%A4VPC%E6%9A%B4%E9%9C%B2CoreDNS%E6%9C%8D%E5%8A%A1)
    * [基于Subnet的ACL实现](https://github.com/kubeovn/kube-ovn/wiki/%E5%9F%BA%E4%BA%8ESubnet%E7%9A%84ACL%E5%AE%9E%E7%8E%B0)
* Pod
    * [Internal-Port实现Pod NIC](https://github.com/kubeovn/kube-ovn/wiki/%E4%BD%BF%E7%94%A8ovs-internal-port-%E5%AE%9E%E7%8E%B0Pod-NIC)
* 固定 IP
    * [Pod 固定 IP 和 Mac](https://github.com/kubeovn/kube-ovn/wiki/Pod-%E5%9B%BA%E5%AE%9A-IP-%E5%92%8C-Mac)
    * [Workload 固定 IP](https://github.com/kubeovn/kube-ovn/wiki/Workload-%E5%9B%BA%E5%AE%9A-IP)
    * [Statefulset 固定 IP](https://github.com/kubeovn/kube-ovn/wiki/StatefulSet-%E5%9B%BA%E5%AE%9A-IP)
    * [webhook使用](https://github.com/kubeovn/kube-ovn/wiki/webhook%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
* 运维操作
    * [Pod SNAT 和 EIP](https://github.com/kubeovn/kube-ovn/wiki/Pod-SNAT-%E5%92%8C-EIP)
    * [多集群网络互联](https://github.com/kubeovn/kube-ovn/wiki/%E5%A4%9A%E9%9B%86%E7%BE%A4%E7%BD%91%E7%BB%9C)
    * [Prometheus 和 Grafana 集成](https://github.com/kubeovn/kube-ovn/wiki/Prometheus-%E5%92%8C-Grafana-%E9%9B%86%E6%88%90)
    * [节点删除](https://github.com/kubeovn/kube-ovn/wiki/%E8%8A%82%E7%82%B9%E5%88%A0%E9%99%A4)
    * [QoS 设置](https://github.com/kubeovn/kube-ovn/wiki/QoS-%E8%AE%BE%E7%BD%AE)
    * [流量镜像](https://github.com/kubeovn/kube-ovn/wiki/%E6%B5%81%E9%87%8F%E9%95%9C%E5%83%8F)
    * [BGP 支持](https://github.com/kubeovn/kube-ovn/wiki/BGP-%E6%94%AF%E6%8C%81)
    * [ovn-central master 节点更换](https://github.com/kubeovn/kube-ovn/wiki/ovn-central-master-%E8%8A%82%E7%82%B9%E6%9B%B4%E6%8D%A2)
    * [更换 master 节点](https://github.com/kubeovn/kube-ovn/wiki/更换-master-节点)
    * [恢复 ovn 数据库](https://github.com/kubeovn/kube-ovn/wiki/OVN-DB-%E6%81%A2%E5%A4%8D)
    * [集成 F5 ECS](https://github.com/kubeovn/kube-ovn/wiki/1.F5-CES-%E9%9B%86%E6%88%90)
* 升级步骤
    * [Kube-OVN 升级文档](https://github.com/kubeovn/kube-ovn/wiki/Kube-OVN-%E5%8D%87%E7%BA%A7)
* 常见故障
    * [udp checksum 校验错误导致宿主机访问 SVC 概率性失败](https://github.com/kubeovn/kube-ovn/wiki/udp-checksum-%E6%A0%A1%E9%AA%8C%E9%94%99%E8%AF%AF%E5%AF%BC%E8%87%B4%E5%AE%BF%E4%B8%BB%E6%9C%BA%E8%AE%BF%E9%97%AE-SVC-%E6%A6%82%E7%8E%87%E6%80%A7%E5%A4%B1%E8%B4%A5)
    * [容器内无法访问 Service](https://github.com/kubeovn/kube-ovn/wiki/%E5%AE%B9%E5%99%A8%E5%86%85%E6%97%A0%E6%B3%95%E8%AE%BF%E9%97%AE-Service)
    * [ovn-central Pod 无法正常启动](https://github.com/kubeovn/kube-ovn/wiki/ovn-central-Pod-%E6%97%A0%E6%B3%95%E6%AD%A3%E5%B8%B8%E8%BF%90%E8%A1%8C)
    * [ovs-ovn Pod Crash 定位](https://github.com/kubeovn/kube-ovn/wiki/%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83ovs-ovn-Pod%E5%87%BA%E7%8E%B0Crash%E5%AE%9A%E4%BD%8D)
    * [Pod 无法进入 Running 状态](https://github.com/kubeovn/kube-ovn/wiki/Pod-%E6%97%A0%E6%B3%95%E8%BF%9B%E5%85%A5-Running-%E7%8A%B6%E6%80%81)
* CNI切换
    * [Flannel切换 Kube-OVN](https://github.com/kubeovn/kube-ovn/wiki/Flannel-CNI%E5%88%87%E6%8D%A2%E4%B8%BAKube-OVN-CNI)
    * [Calico切换 Kube-OVN](https://github.com/kubeovn/kube-ovn/wiki/Calico-CNI%E5%88%87%E6%8D%A2Kube-OVN-CNI)
# 性能测试
***
* [阿里云](https://github.com/kubeovn/kube-ovn/wiki/阿里云测试)

# 功能列表

| 功能     | 介绍                                                                                                                                                                                                                                                                                                                                                                                    |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 开源     | Apache2.0                                                                                                                                                                                                                                                                                                                                                                               |
| 子网     | 1. 支持 namespace 和子网绑定<br> 2. 每个子网可以有自己的 CIDR，网关，网络策略和出网网关设置 <br>3. 子网可保留 IP 不被容器使用 <br>4. 支持 IPv6 子网，容器可获得 IPv6 地址 <br>5. 分布式虚拟交换机/路由器，数据平面无单点                                                                                                                                                                |
| 固定IP   | 1. Pod 支持固定 IP/Mac <br>2. Workload 类型（deployment/statefulset/daemonset/job） 可以通过 ippool 固定 IP <br>3. StatefulSet 支持 IP 复用，StatefulSet 生命周期内，Pod 按名字复用 IP 信息（可第一次随机分配，分配后生命周期内固定）                                                                                                                                                   |
| 出网方式 | 1. 分布式网关，每个机器作为当前机器上容器的出网网关，开启 NAT 的情况下出网地址为容器所在机器地址 <br>2. 集中式网关，每个子网可以指定集群中的某台机器作为出网网关，开启 NAT 的情况下出网地址为网关机器地址<br> 3. 容器地址直接对外暴露，关闭 NAT 控制，容器 IP 直接对外，需要在外部路由器上加一条静态路由将容器网段流量引入集群内任意一台机器<br> 5. 集中式网关 active-backup 模式高可用 |
| 安全     | 1. 支持 Kubernetes NetworkPolicy，使用 ovs 流表实现，不需要 iptables <br> 2. 支持子网级别的网络控制，简化使用<br>3. 支持双向带宽 QoS 控制，可以动态更改 Pod 出入网络带宽<br>4. 启用 port security，避免 IP 和 Mac spoofing<br>5. 流量镜像，可将所有容器网络间通信流量复制，方便之后做审计和故障排查                                                                                     |
| 部署     | 1. CentOS 7.5/7.6 /Ubuntu 16.04/ Ubuntu 18.04 <br> 2. Kubernetes >= 1.11 <br>3. OVN 集群模式高可用<br> 4. 控制器高可用<br> 5. 控制平面升级不影响数据平面<br> 6. kubespray/kubeasz集成                                                                                                                                                                                                   |
| 其他     | 1. 流表实现 Service 降低 iptable 使用 <br> 2. 主机网卡选择支持 <br>3. 容器网卡 MTU 设置<br> 4. kubectl 插件检测网络状态                                                                                                                                                                                                                                                                 |
