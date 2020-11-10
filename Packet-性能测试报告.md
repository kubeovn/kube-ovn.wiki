本测试主要在阿里云上进行，测试在物理机环境下使用 Kube-OVN 容器网络的性能表现，测试指标为 host 网络模式和 Kube-OVN 网络模式网络吞吐量的比较。

机器环境：Packet 达拉斯区 s1.large.x86，2 * Intel Xeon E5-2620V4 @2.1GHz，128GB 内存 2* 10Gbps NIC

OS：CentOS 7.6.1810, Kernel  3.10.0-957.12.2.el7.x86_64

Kubernetes：1.13.4, 3 个节点，master 上可运行工作负载，300 个背景Pod，每个节点 100 个 Pod，背景 Pod 无网络流量

Kube-OVN: v0.7.0

测试工具：iperf3