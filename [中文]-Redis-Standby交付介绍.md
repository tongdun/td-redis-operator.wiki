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
  name: redisstandbies.cache.tongdun.net
spec:
  group: cache.tongdun.net
  names:
    kind: RedisStandby
    listKind: RedisStandbyList
    plural: redisstandbies
    singular: redisstandby
  scope: Namespaced
  subresources:
    status: {}
  validation:
    openAPIV3Schema:
      description: RedisStandby defines application redis masterslave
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
          description: Spec defines the desired props of redis master slave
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
              description: Image defines image of redis master slave
              type: string
            monitorimage:
              type: string
            netmode:
              type: string
            realname:
              type: string
            secret:
              description: Secret defines secret for redis
              type: string
            sentinelimage:
              description: SentinelImage defines image of sentinel
              type: string
            storageclass:
              type: string
            vip:
              type: string
          required:
          - app
          - image
          - monitorimage
          - netmode
          - realname
          - sentinelimage
          - storageclass
          - vip
          type: object
        status:
          description: Status defines the current status of redis master slave
          properties:
            capacity:
              type: integer
            clusterIP:
              description: ClusterIP defines internal cluster ip used by redis master
              type: string
            externalip:
              type: string
            gmtCreate:
              description: Resource create time
              type: string
            phase:
              description: Phase defines a phase
              type: string
          required:
          - clusterIP
          - externalip
          - gmtCreate
          - phase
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

</div>