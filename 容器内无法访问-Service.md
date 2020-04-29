使用 dmesg 检查内核中是否有 openvswitch conntrack 相关的错误

```bash
netlink：Unknown conntrack attr (type=6, max=5)
openvswitch: netlink: Flow actions may not be safe on all matching packets.
```
如果存在对应日志则说明内核自带的 OVS 模块版本过低。

如果使用的是 4 系列内核，请升级至 4.14 之后的版本或者手动编译 OVS 内核模块。

如果使用的是 CentOS 7，请使用 CentOS 官方提供的内核，并升级至 3.10.0-957 之后的版本。 