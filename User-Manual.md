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
<p>1. 在主页点击资源条目对应的删除按钮并确定可以直接删除。</p>
<p>2. 资源创建分主备和集群两种类型，创建的规格基本和主流公有云Redis产品对齐。</p>
<p>3. 关于开启NodeIP，NodeIP开启前提是K8S有对应的外部网络方案，并提供实际IP，这样结合svc NodePort方式，开启外部IP后将提供VIP:Nodeport的访问方式。</p>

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