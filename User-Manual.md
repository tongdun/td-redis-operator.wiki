<h1>Instructions for use</h1>
<h3>Overview</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-main.png" height="500" alt=""></p>
</pre>
<p>Overview page provides information and simple search and detailed information and function entrance.</p>

<h3>CRUD</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-create-ms.png" height="500" alt=""></p>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-create-cluster.png" height="500" alt=""></p>
</pre>
<p>1. You can remove it from the overview page, point out to the back side of redis.</p>
<p>2. Supporting HA and Cluster type, can be arranged according to the built-in standard.</p>
<p>3. NodeIP usage premise: K8S compatible external network scheme, also provides actual IP, this combined svc NodePort method.</p>
<p>4. `VIP: Nodeport` visit method provided by external IP for Qi.</p>

<h3>功能页</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-operator.png" height="500" alt=""></p>
</pre>
提供以下功能
<p>1.  查看密码，提供获取明文Redis Auth密码</p>
<p>2.  慢查询分析，可以获取Redis的慢查询来进行问题定位</p>
<p>3.  清空数据</p>
<p>4.  对现存资源进行升降配，这部分是动态调整的，不影响业务</p>

<h3>配置修改</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-config.png" height="500" alt=""></p>
</pre>
<p>暴露大多数可能调整的核心参数，均可动态调整</p>