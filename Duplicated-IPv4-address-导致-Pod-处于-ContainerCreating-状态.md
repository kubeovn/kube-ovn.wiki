## 版本
Kube-OVN 1.6.0+

## 现象
Pod 处于 ContainerCreating 状态，describe pod 显示如下信息
```bash
ovn-nbctl: Error on switch ovn-default: duplicate IPv4 address 'x.x.x.x' found on logical switch port  xxxx
```