> Wiki 下的中文文档将不在维护，请访问我们最新的[中文文档网站](https://kubeovn.github.io/docs/)，获取最新的文档更新。

## 版本
Kube-OVN 1.6.0+

## 现象
Pod 处于 ContainerCreating 状态，describe pod 显示如下信息
```bash
ovn-nbctl: Error on switch ovn-default: duplicate IPv4 address 'x.x.x.x' found on logical switch port  xxxx
```

## 解决方法
重启 kube-ovn-controller 触发 ipam 重新计算，观察 pod 是否可以恢复
