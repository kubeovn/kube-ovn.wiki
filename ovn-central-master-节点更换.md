> Wiki 下的中文文档将不在维护，请访问我们最新的[中文文档网站](https://kubeovn.github.io/docs/)，获取最新的文档更新。

ovn-central 默认运行在 `kube-ovn/role=master` 节点上，通过 raft 协议组成集群保证数据库一致性。

如果需要更换运行节点，请注意不要一次更换大于一半的节点数，否则将出现数据丢失情况。

操作步骤：

1. 选择要部署 ovn-central 的新节点并增加 `kube-ovn/role=master` 标签
2. 删除需要下线节点的 `kube-ovn/role=master` 标签
3. 更新 ovn-central deployment， 将 NODE_IPS 更新为新的 IP 列表
4. 等待更新成功
