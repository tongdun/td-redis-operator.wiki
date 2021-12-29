<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">资源实例</h3>

```
kind: RedisCluster
metadata:
  name: redis-cluster-trump
  namespace: redis
spec:
  app: cluster-trump
  capacity: 32768
  dc: hz
  env: demo
  image: 10.58.11.90:55000/redis-cluster:0.2
  monitorimage: 10.58.11.90:55000/redis-exporter:1.0
  netmode: ClusterIP
  proxyimage: 10.58.11.90:55000/predixy:1.0
  proxysecret: "123"
  realname: demo
  secret: abc
  size: 3
  storageclass: ""
  vip: 172.17.128.8
```
<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">参数说明</h3>

```
app          关联应用，注意name目前需要要求等于redis-{app},如示例
capacity     容量，单位Mb
dc           机房
env          可选（demo，staging，prodction）
image        redis镜像
monitorimage exporter镜像
netmode      网络模式（ClusterIP、NodePort）
proxyimage   代理镜像
proxysecret  代理密码
realname     负责人
secret       redis密码
size         集群group数量
storageclass pvc
vip          无实际功能


```

</div>
