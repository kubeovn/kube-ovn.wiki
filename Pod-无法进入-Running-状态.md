> Wiki 下的中文文档将不在维护，请访问我们最新的[中文文档网站](https://kubeovn.github.io/docs/)，获取最新的文档更新。

kubectl describe pod 查看最近的错误事件信息，可看到如下几种错误信息

1. `no address allocated to pod , please see kube-ovn-controller logs to find errors`

    查看 kube-ovn-controller 日志，观察错误日志

2. `network not ready after 200 ping`

    a. 查看是否存在 networkpolicy 导致 pod 无法访问所在子网网关
    b. `kubectl ko sbctl show` 查看对应 pod 是否存在于对应 chassis 的 portbinding 里，如果不存在重启对应节点的 ovs-ovn 容器

3. `AcquireAddressFailed` 
    
    查看是否存在 IP 冲突
