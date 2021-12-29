# Redis Standby Delivery Example

## CRD Example

<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">Resource instance</h3>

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
<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">Parameter Description</h3>

```
app           Associated application
capacity      Capacity, unit Mb
dc            Data Center
env           Optional（demo，production）
image         Redis image
monitorimage  Exporter image
netmode       Network mode, Optional（ClusterIP、NodePort）
realname      Admin user name
secret        secret
sentinelimage sentinel image
storageclass  Kubernetes PVC
vip           External network access address, Reserved function

```

</div>

<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">Resource access and display</h3>

Resource address 10.246.183.54

Note that it is reasonable for one of the nodes to be in a `notReady` state, see the principle for details.

```
# kubectl -n redis get pod
redis-standby-tom-0                            2/2     Running   0          3h53m
redis-standby-tom-1                            1/2     Running   0          3h53m
sentinel-standby-tom-0                         1/1     Running   0          3h53m
sentinel-standby-tom-1                         1/1     Running   0          3h53m
sentinel-standby-tom-2                         1/1     Running   0          3h53m
# kubectl -n redis get svc
NAME                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)     AGE
predixy-redis-cluster-trump   ClusterIP   10.246.183.54   <none>        6379/TCP    4h

```

</div>

