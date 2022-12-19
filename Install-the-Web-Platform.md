<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">

<h3>Pre-preparation notes</h3>

Pre-preparation notes:
* The latest image is pushed to <a href="https://hub.docker.com/u/tongduncloud/">tongduncloud public container image center</a>, you can modify the container image address in the deployment file as needed.
* Install via HELM: support HELM deployment method, HELM integrates operator and web management dashboard. Using HELM can fully automate the deployment of operators and web management dashboard.
* Install via YAML: Before using YAML to install the web management dashboard, you need to complete the operator deployment of td-redis-operator.
<br>

<h3>Install the web management dashboard via HELM</h3>

You can set parameters "--set type=manager" to install the web management dashboard of td-redis-operator.

```
$ helm install --namespace=redis [RELEASE_NAME] td-redis-operator/td-redis-operator --set type=manager
```

More references:
[Install via HELM](https://github.com/tongdun/td-redis-operator/wiki/Install-td-redis-operator-via-HELM)

<br>

<h3>Install the web management dashboard via YAML</h3>

```
$ kubectl apply -f https://raw.githubusercontent.com/tongdun/td-redis-operator/main/deploy/web-deploy.yaml
$ kubectl -n redis get svc manager
NAME      TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
manager   ClusterIP   10.59.52.4   <none>        8088/TCP   7d1h
```

The "cluster ip:port" shown above is the service address.
<br>
If the K8S cluster does not communicate with the external network, you can consider changing the SVC type to "nodeport", and use nodeport for external access.

<br>
