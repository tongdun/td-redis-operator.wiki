<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">
部署前划重点:

* 最新镜像推送在<a href="https://hub.docker.com/u/tongduncloud/">tongduncloud镜像仓库</a>,请根据需求修改部署文件中镜像地址
* web manager yaml部署之前需要完成operator完整部署
* 除了yaml部署同样支持helm部署，helm部署集成operator部署和web部署

<h3>YAML</h3>

```
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/deploy/web-deploy.yaml
$ kubectl -n redis get svc manager
NAME      TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
manager   ClusterIP   10.59.52.4   <none>        8088/TCP   7d1h
获取的cluster ip:port即服务地址，如果k8s和外部网络不通，考虑svc类型改为node port方式
```
<h3>HELM</h3>

```
设置参数--set type=manager 安装WEB管理平台
$ helm install --namespace=redis [RELEASE_NAME] td-redis-operator/td-redis-operator --set type=manager
```
更多参考:
[使用Helm部署](https://github.com/tongdun/td-redis-operator/wiki/Helm部署)

