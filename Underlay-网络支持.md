默认情况下 OVN 使用 Geneve 对跨主机流量进行封装，在基础设施之上抽象出一层虚拟的 overlay 网络。对于希望容器网络直接使用物理网络地址段情况，可以将 Kube-OVN 工作在 Underlay 模式，可以直接给容器分配物理网络中的地址资源，达到更好的性能以及和物理网络的连通性。

## 功能限制
该模式下 Kube-OVN 网络表现和 Macvlan 类似，但相比 Macvlan 提供了地址管理，固定IP，服务发现，网络策略和 QoS 等功能。但由于该模式下容器网络直接使用物理网络资源进行包转发，Geneve 模式下的 SNAT/EIP， 分布式网关/集中式网关等 L3 功能无法使用。

## 硬件环境要求
当前模式下需要宿主机将一块网卡桥接到 ovs bridge 中提供容器和物理网络直通的功能。~~该网卡桥接后无法用于主机间通信，因此宿主机需要有多网卡分别承担管理流量和容器流量~~。从 1.7.0 版本开始，Kube-OVN 会将网卡的 Mac 地址、IP 地址、路由以及 MTU 将转移或复制至对应的 OVS Bridge，以支持单网卡部署 Underlay 网络。OVS Bridge 名称格式为 `br-PROVIDER_NAME`，`PROVIDER_NAME` 为 Provider 网络名称（默认为 provider）。

## 安装方式
1. 下载安装脚本
```bash
wget https://raw.githubusercontent.com/kubeovn/kube-ovn/release-1.7/dist/images/install.sh
```

2. 修改脚本中相应配置
```bash
NETWORK_TYPE          设置为 vlan
VLAN_INTERFACE_NAME   设置为宿主机上承担容器流量的网卡，例如 eth1
VLAN_ID               设置为 0 
POD_CIDR              设置为物理网络 CIDR， 例如 192.168.1.0/24
POD_GATEWAY           设置为物理网络网关，例如192.168.1.1
EXCLUDE_IPS           排除范围，避免容器网段和物理网络已用 IP 冲突，例如 192.168.1.1..192.168.1.100
```

3. 运行安装脚本
```bash
bash install.sh
```

## 容器创建
可按正常容器创建方式进行创建，查看容器 IP 是否在规定范围内，以及容器是否可以和物理网络互通。

如有固定 IP 需求，可参考 [Pod 固定IP 和 Mac](https://github.com/kubeovn/kube-ovn/wiki/Pod-%E5%9B%BA%E5%AE%9A-IP-%E5%92%8C-Mac)