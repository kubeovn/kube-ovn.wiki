从 v1.7.0 开始，Kube-OVN 提供每个大版本和小版本内的升级脚本，用户可以使用对应的脚本进行升级。

## 脚本下载

[1.7 升级 1.8.2](https://raw.githubusercontent.com/kubeovn/kube-ovn/master/dist/images/update/1.7-1.8.2.sh)

[1.8.0 升级 1.8.2](https://raw.githubusercontent.com/kubeovn/kube-ovn/master/dist/images/update/1.8.0-1.8.2.sh)

[1.8.2 升级 1.9.0](https://raw.githubusercontent.com/kubeovn/kube-ovn/master/dist/images/update/1.8.2-1.9.0.sh)

## 使用方式

1. 下载对应脚本
2. 修改脚本内 `IMAGE` 参数，改为本地对应的仓库
3. bash 执行响应脚本