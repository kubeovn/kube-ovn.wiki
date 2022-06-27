> Wiki 下的中文文档将不在维护，请访问我们最新的[中文文档网站](https://kubeovn.github.io/docs/)，获取最新的文档更新。

Kube-OVN 提供了对应的 kubectl 插件，帮助用户可以快速的查询 ovn 数据库，tracing 数据链路，并对某个容器进行 tcpdump。

*注意*：kubectl 插件需要 kubernetes >=1.12 版本支持

# 安装
1. 获取 kubectl-ko 文件
```bash
wget https://raw.githubusercontent.com/kubeovn/kube-ovn/release-1.5/dist/images/kubectl-ko
```

2. 将文件移动到 $PATH 下的一个路径，例如 `/usr/local/bin`
```bash
mv kubectl-ko /usr/local/bin/kubectl-ko
```

3. 给 `kubectl-ko` 文件增加可执行权限
```bash
chmod +x /usr/local/bin/kubectl-ko
```

4. 检查插件状态
```bash
[root@kube-ovn01 ~]# kubectl plugin list
The following compatible plugins are available:

/usr/local/bin/kubectl-ko
```

# 使用
```bash
kubectl ko {subcommand} [option...]
Available Subcommands:
  nbctl [ovn-nbctl options ...]    invoke ovn-nbctl
  sbctl [ovn-sbctl options ...]    invoke ovn-sbctl
  tcpdump {namespace/podname} [tcpdump options ...]    capture pod traffic
  trace {namespace/podname} {target ip address} {icmp|tcp|udp} [target tcp or udp port]    invoke ovn-trace to check the microflow
```
