Kube-OVN 添加了对双栈功能的支持，可以通过配置子网CIDR来控制双栈地址分配。

1. 前提条件
   1. 为了配置CNI支持双栈，需要K8S开启双栈feature-gates，IPv6DualStack取值设置为true，参考Kubernetes官方指导
   [dual-stack](https://kubernetes.io/docs/concepts/services-networking/dual-stack)

   2. 系统需要开启IPv6功能，IPv6使能检查参考[准备工作](https://github.com/alauda/kube-ovn/wiki/%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)

2. 目前在主干代码提供了适配双栈的自动化安装命令和脚本，会在1.6版本正式发布。

   Makefile下载
   ```bash
   wget https://github.com/alauda/kube-ovn/blob/master/Makefile
   ```
   安装脚本下载
   ```bash
   wget https://github.com/alauda/kube-ovn/blob/master/dist/images/install.sh
   ```
   利用Makefile安装，执行如下两条命令
   ```bash
   make kind-init-dual
   make kind-install-dual
   ```

3. 配置双栈，需要设置子网CIDR取值为`cidr=<IPv4 CIDR>,<IPv6 CIDR>`格式。例如配置默认子网为双栈网络，则设置参数
`--default-cidr="10.16.0.0/16,fd00:10:16::/64"`。
   申请地址的Pod可以从该子网分配一个IPv4和一个IPv6地址，分配结果体现在Pod Annotation中。
   
   查看Pod信息显示
```
mac@localhost ~ % kubectl get pod kube-ovn-pinger-vk7d6 -n kube-system -o yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    ovn.kubernetes.io/allocated: "true"
    ovn.kubernetes.io/cidr: 10.16.0.0/16,fd00:10:16::/64
    ovn.kubernetes.io/gateway: 10.16.0.1,fd00:10:16::1
    ovn.kubernetes.io/ip_address: 10.16.0.9,fd00:10:16::9
    ovn.kubernetes.io/logical_switch: ovn-default
    ovn.kubernetes.io/mac_address: 00:00:00:14:88:09
    ovn.kubernetes.io/network_types: geneve
    ovn.kubernetes.io/routed: "true"
  creationTimestamp: "2020-12-21T07:40:01Z"
...
podIP: 10.16.0.9
  podIPs:
  - ip: 10.16.0.9
  - ip: fd00:10:16::9
```
4. 对于IP和Subnet资源，区分开了IPv4和IPv6地址
```bash
mac@localhost ~ % kubectl get ips
NAME                                                         V4IP         V6IP             MAC                 NODE                     SUBNET
coredns-f9fd979d6-9448b.kube-system                          10.16.0.8    fd00:10:16::8    00:00:00:D6:16:9A   kube-ovn-control-plane   ovn-default
coredns-f9fd979d6-smgjt.kube-system                          10.16.0.7    fd00:10:16::7    00:00:00:17:E4:14   kube-ovn-worker          ovn-default
kube-ovn-pinger-25bd9.kube-system                            10.16.0.10   fd00:10:16::a    00:00:00:A6:2C:83   kube-ovn-control-plane   ovn-default
kube-ovn-pinger-vk7d6.kube-system                            10.16.0.9    fd00:10:16::9    00:00:00:14:88:09   kube-ovn-worker          ovn-default
local-path-provisioner-78776bfc44-n9klh.local-path-storage   10.16.0.11   fd00:10:16::b    00:00:00:9F:2C:FB   kube-ovn-worker          ovn-default
node-kube-ovn-control-plane                                  100.64.0.2   fd00:100:64::2   00:00:00:6C:96:3B   kube-ovn-control-plane   join
node-kube-ovn-worker                                         100.64.0.3   fd00:100:64::3   00:00:00:47:B8:A6   kube-ovn-worker          join
mac@localhost ~ %
mac@localhost ~ % kubectl get subnet
NAME          PROVIDER   VPC           PROTOCOL   CIDR                             PRIVATE   NAT     DEFAULT   GATEWAYTYPE   V4USED   V4AVAILABLE   V6USED   V6AVAILABLE
join          ovn        ovn-cluster   Dual       100.64.0.0/16,fd00:100:64::/64   false     false   false                   2        65531         2        1.8446744073709552e+19
ovn-default   ovn        ovn-cluster   Dual       10.16.0.0/16,fd00:10:16::/64     false     true    true      distributed   5        65528         5        1.8446744073709552e+19
mac@localhost ~ %
```

5. 目前官方在K8S 1.20版本之后支持Service的双栈，Kube-OVN还没有对Service进行双栈适配。

