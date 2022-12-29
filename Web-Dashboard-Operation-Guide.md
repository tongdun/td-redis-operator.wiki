
<h3>Overview</h3>
<pre>
<p><img src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-main.png" alt=""></p>
</pre>
<p>Overview page provides information and simple search and detailed information and function entrance.</p>
<br>

<h3>Create Redis</h3>
<pre>
<p><img src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-create-ms.png" alt=""></p>
<p><img src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-create-cluster.png" alt=""></p>
</pre>
<p>1. You can remove it from the overview page, point out to the back side of redis.</p>
<p>2. Supporting HA and Cluster type, can be arranged according to the built-in standard.</p>
<p>3. NodeIP usage premise: K8S compatible external network scheme, also provides actual IP, this combined svc NodePort method.</p>
<p>4. After the external IP is enabled, the web management dashboard will automatically display the external access method of "VIP:Nodeport", and you can use it to directly access redis.</p>
<br>

<h3>Details page</h3>
<pre>
<p><img src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-operator.png" alt=""></p>
</pre>

Provides the following functions:
<p>1. View password: provide to obtain plaintext Redis Auth password. </p>
<p>2. Slow query analysis: You can obtain the slow query of Redis to locate the problem. </p>
<p>3. Elastic scaling: The allocation of existing resources is adjusted dynamically. During the adjustment period, the service runs normally. </p>
<p>4. Clear data</p>
<br>

<h3>Configuration</h3>
<pre>
<p><img src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-config.png" alt=""></p>
</pre>
<p>Most of the key parameters can support dynamic configuration.</p>
<br>
