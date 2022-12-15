<h1>Instructions for use</h1>
<h3>Overview</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-main.png" height="500" alt=""></p>
</pre>
<p>Overview page provides information and simple search and detailed information and function entrance.</p>

<h3>Create Redis</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-create-ms.png" height="500" alt=""></p>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-create-cluster.png" height="500" alt=""></p>
</pre>
<p>1. You can remove it from the overview page, point out to the back side of redis.</p>
<p>2. Supporting HA and Cluster type, can be arranged according to the built-in standard.</p>
<p>3. NodeIP usage premise: K8S compatible external network scheme, also provides actual IP, this combined svc NodePort method.</p>
<p>4. "VIP:Nodeport" visit method provided by external IP for Qi.</p>

<h3>Function page</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-operator.png" height="500" alt=""></p>
</pre>

Provides the following functions:
<p>1. View password: provide to obtain plaintext Redis Auth password. </p>
<p>2. Slow query analysis: You can obtain the slow query of Redis to locate the problem. </p>
<p>3. Elastic scaling: The allocation of existing resources is adjusted dynamically. During the adjustment period, the service runs normally. </p>
<p>4. Clear data</p>


<h3>Configuration page</h3>
<pre>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-config.png" height="500" alt=""></p>
</pre>
<p>Most of the core parameters support dynamic adjustment.</p>