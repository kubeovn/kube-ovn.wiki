## 版本
Kube-OVN 1.6.0+

## 现象
SVC 的 Endpoint 为容器网络 Pod，从宿主机访问 SVC ClusterIP+Port 概率性出现请求卡主，需要半分钟左右才会返回

## 排查方法
观察 Endpoint 内 Pod 所在宿主机的系统日志，通过 dmesg 可看到类似如下日志,则可判断由于 udp checksum 问题导致请求失败
```bash
[ 8702.057455] UDP: bad checksum. From 192.168.16.44:13066 to 192.168.16.45:6081 ulen 98
[ 8702.097551] UDP: bad checksum. From 192.168.16.44:4234 to 192.168.16.45:6081 ulen 98
[ 8702.128824] UDP: bad checksum. From 192.168.16.44:11537 to 192.168.16.45:6081 ulen 98
[ 8702.385434] UDP: bad checksum. From 192.168.16.44:32102 to 192.168.16.45:6081 ulen 98
[ 8703.099713] UDP: bad checksum. From 192.168.16.44:4234 to 192.168.16.45:6081 ulen 98
[ 8703.388079] UDP: bad checksum. From 192.168.16.44:32102 to 192.168.16.45:6081 ulen 98
```

## 解决方法
关闭 Geneve 的 udp checksum 校验，修改 kube-system/kube-ovn-cni daemonset 的启动参数,将 `--encap-checksum=false`
```yaml
    spec:
      containers:
      - args:
        - --enable-mirror=false
        - --encap-checksum=false
        - --service-cluster-ip-range=10.96.0.0/12
```