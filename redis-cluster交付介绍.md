 <div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">
<h3>CRD</h3>

```
apiVersion: apiextensions.k8s.io/v1beta1
kind: CustomResourceDefinition
metadata:
  annotations:
    controller-gen.kubebuilder.io/version: v0.3.0
  creationTimestamp: null
  name: redisclusters.cache.tongdun.net
spec:
  group: cache.tongdun.net
  names:
    kind: RedisCluster
    listKind: RedisClusterList
    plural: redisclusters
    singular: rediscluster
  scope: Namespaced
  subresources:
    status: {}
  validation:
    openAPIV3Schema:
      description: RedisCluster defines application redis cluster
      properties:
        apiVersion:
          description: 'APIVersion defines the versioned schema of this representation
            of an object. Servers should convert recognized schemas to the latest
            internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources'
          type: string
        kind:
          description: 'Kind is a string value representing the REST resource this
            object represents. Servers may infer this from the endpoint the client
            submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds'
          type: string
        metadata:
          type: object
        spec:
          description: Spec defines the desired props of redis cluster
          properties:
            app:
              type: string
            capacity:
              description: Redis memory capacity
              type: integer
            dc:
              type: string
            env:
              type: string
            image:
              description: Image defines image of redis cluster
              type: string
            monitorimage:
              type: string
            netmode:
              type: string
            proxyimage:
              type: string
            proxysecret:
              type: string
            realname:
              type: string
            secret:
              description: Secret defines secret for redis
              type: string
            size:
              type: integer
            storageclass:
              type: string
            vip:
              type: string
          required:
          - app
          - image
          - monitorimage
          - netmode
          - proxyimage
          - proxysecret
          - realname
          - size
          - storageclass
          - vip
          type: object
        status:
          description: Status defines the current status of redis cluster
          properties:
            capacity:
              type: integer
            clusterIP:
              description: ClusterIP defines internal cluster ip used by redis cluster
              type: string
            externalip:
              type: string
            gmtCreate:
              description: Resource create time
              type: string
            phase:
              description: Phase defines a phase
              type: string
            size:
              type: integer
            slots:
              additionalProperties:
                items:
                  type: string
                type: array
              description: slots info
              type: object
          required:
          - clusterIP
          - externalip
          - gmtCreate
          - phase
          - size
          - slots
          type: object
      type: object
  version: v1alpha1
  versions:
  - name: v1alpha1
    served: true
    storage: true
status:
  acceptedNames:
    kind: ""
    plural: ""
  conditions: []
  storedVersions: []
```
<h3 style="color: #333333; background-image: none; margin-top: 10px; margin-bottom: 10px; font-family: Arial, Helvetica, FreeSans, sans-serif;">CR示例</h3>

```
apiVersion: cache.tongdun.net/v1alpha1
kind: RedisStandby
metadata:
  name: redis-standby-tom
  namespace: redis
spec:
  capacity: 1000
  image: registry.xxxxx.me/db/redis-standby:0.7
  sentinelimage: registry.xxxxx.me/db/sentinel-standby:0.6
  secret: "123"
  dc: hz
  env: production
  app: standby-tom
  vip: 10.57.36.8
  netmode: ClusterIP
  storageclass: ""
```
```
- apiVersion: cache.tongdun.net/v1alpha1
  kind: RedisCluster
  metadata:
    creationTimestamp: "2021-09-07T08:10:22Z"
    generation: 1
    name: redis-cluster-rta
    namespace: redis-cluster
    resourceVersion: "2712604812"
    selfLink: /apis/cache.tongdun.net/v1alpha1/namespaces/redis-cluster/redisclusters/redis-cluster-rta
    uid: 0c4c61b3-0fb3-11ec-994b-246e9634b5c8
  spec:
    app: cluster-rta
    capacity: 32768
    dc: hz
    env: production
    image: registry.hz.td/db/redis-cluster:0.2
    monitorimage: registry.hz.td/db/redis-exporter:1.0
    netmode: ClusterIP
    proxyimage: registry.hz.td/db/predixy:1.0
    proxysecret: FMzA7L89uKDo2taq
    realname: jinyang.wang
    secret: FMzA7L89uKDo2taq
    size: 3
    storageclass: ""
    vip: ""
  status:
    capacity: 32768
    clusterIP: 10.158.12.72:6379
    externalip: ""
    gmtCreate: "2021-09-07 08:10:51"
    phase: Ready
    size: 3
    slots:
      redis-cluster-rta-0:
      - 5461-10922
      redis-cluster-rta-1:
      - 10923-16383
      redis-cluster-rta-2:
      - 0-5460
```

</div>