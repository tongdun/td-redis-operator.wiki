<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">

Pre-preparation notes:
* The latest image is pushed to <a href="https://hub.docker.com/u/tongduncloud/">tongduncloud public container image center</a>, you can modify the container image address in the deployment file as needed.
* Use HELM installation method: support HELM deployment method, HELM integrates operator and web platform. Using HELM can fully automate the deployment of operators and web platforms.
* Using YAML installation method: Before using YAML to install the web platform, you need to complete the operator deployment of td-redis-operator.


<h3>Use HELM installation method</h3>

```
设置参数--set type=manager 安装WEB管理平台
$ helm install --namespace=redis [RELEASE_NAME] td-redis-operator/td-redis-operator --set type=manager
```
更多参考:
[使用Helm部署](https://github.com/tongdun/td-redis-operator/wiki/Helm部署)

<h3>Using YAML installation method</h3>

```
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/deploy/web-deploy.yaml
$ kubectl -n redis get svc manager
NAME      TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
manager   ClusterIP   10.59.52.4   <none>        8088/TCP   7d1h
获取的cluster ip:port即服务地址，如果k8s和外部网络不通，考虑svc类型改为node port方式
```
