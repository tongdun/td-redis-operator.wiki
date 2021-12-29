# Redis Standby Delivery Example

## CRD Example

<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">资源实例</h3>

```
kind: RedisStandby
metadata:
  name: redis-standby-tom
  namespace: redis
spec:
  app: standby-tom
  capacity: 2048
  dc: hz
  env: demo
  image: tongduncloud/redis-standby:1.0
  monitorimage: tongduncloud/redis-exporter:1.0
  netmode: ClusterIP
  realname: sa
  secret: "123"
  sentinelimage: tongduncloud/sentinel-standby:0.8
  storageclass: ""
  vip: 172.17.128.8

```
<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">参数说明</h3>

```

```

</div>
