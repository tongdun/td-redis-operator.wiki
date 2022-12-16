# Install td-redis-operator via HELM

<h3>Precautions before deployment:</h3>

* The latest image is pushed in <a href="https://hub.docker.com/u/tongduncloud/">image warehouse of tongduncloud</a>, please modify the mirror address in the deployment file according to your needs.
* Due to different user environments, you need to specify ENV in the process of creating CR objects. Currently, three types (demo, staging, production) are provided. The main difference lies in cpu/memory request/limit and pod affinity. For example, the demo level has no resources and affinity High degree of requirements, production requires fixed resources and pods distributed in different pods, if only simple nodes can not be deployed in the production environment.
* In addition to yaml deployment, helm deployment is also supported.

<h3>YAML deployment command:</h3>

```
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/deploy/deploy.yaml
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/cr/redis_cluster.yaml
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/cr/redis_standby.yaml

```

<h3>Install the web management platform:</h3>

```
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/deploy/web-deploy.yaml
```

You can <a href="https://github.com/tongdun/td-redis-operator/wiki/Install-the-Web-Platform">click here to view more installation instructions about the web management platform</a>.
