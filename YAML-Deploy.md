<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">

Precautions before deployment:

* The latest image is pushed in <a href="https://hub.docker.com/u/tongduncloud/">td mirror warehouse</a>, please modify the mirror address in the deployment file according to your needs.
* Due to different user environments, you need to specify ENV in the process of creating CR objects. Currently, three types (demo, staging, production) are provided. The main difference lies in cpu/memory request/limit and pod affinity. For example, the demo level has no resources and affinity High degree of requirements, production requires fixed resources and pods distributed in different pods, if only simple nodes can not be deployed in the production environment.
* In addition to yaml deployment, helm deployment is also supported.

<h3>YAML deployment command:</h3>

```
kubectl apply -f https://github.com/tongdun/td-redis-operator/tree/main/deploy/deploy.yaml
kubectl apply -f https://github.com/tongdun/td-redis-operator/tree/main/cr/redis_cluster.yaml
kubectl apply -f https://github.com/tongdun/td-redis-operator/tree/main/cr/redis_standby.yaml

```
