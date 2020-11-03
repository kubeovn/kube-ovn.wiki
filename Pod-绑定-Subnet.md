默认情况下，Pod 会自动继承 Namespace 所属子网，用户不需要主动进行配置。如果用户需要手动指定 Pod 属于另一个和当前 Namespace 所属子网不同的子网，则需要手动修改 `logical_switch` 注解。本功能从 v1.5.1 后开始支持。 
```
apiVersion: v1
kind: Pod
metadata:
  annotations:
    ovn.kubernetes.io/logical_switch: another-subnet
  namespace: default
  name: another-subnet-pod
```