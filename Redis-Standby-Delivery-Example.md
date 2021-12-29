# Redis Standby Delivery Example

## CRD Example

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
```
kind: RedisStandby
metadata:
  name: redis-standby-tom
  namespace: redis
spec:
  app: standby-tom
  capacity: 2048
  dc: hz
  env: production
  image: 10.58.11.90:55000/redis-standby:1.0
  monitorimage: 10.58.11.90:55000/redis-exporter:1.0
  netmode: ClusterIP
  realname: sa
  secret: "123"
  sentinelimage: 10.58.11.90:55000/sentinel-standby:0.8
  storageclass: ""
  vip: 172.17.128.8
```

</div>
