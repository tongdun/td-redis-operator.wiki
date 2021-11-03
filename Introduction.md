<h1>项目介绍</h1>
<p style="margin-top: 15px; margin-bottom: 15px; color: #333333; font-family: Helvetica, arial, freesans, clean, sans-serif; font-size: 15px; line-height: 25px;">名称：td-redis-operator</p>
<p style="margin-top: 15px; margin-bottom: 15px; color: #333333; font-family: Helvetica, arial, freesans, clean, sans-serif; font-size: 15px; line-height: 25px;">语言： 纯go开发</p>
<p style="margin-top: 15px; margin-bottom: 15px; color: #333333; font-family: Helvetica, arial, freesans, clean, sans-serif; font-size: 15px; line-height: 25px;">定位： 基于云原生技术，实现Redis主备/集群资源生命周期、HA、常规运维操作管理. </p>
<p> </p>
<h1>工作原理</h1>
<p><img width="848" src="https://github.com/tongdun/td-redis-operator/blob/gaoshengL-patch-1/1.png" height="500" alt=""></p>
<p>原理描述：</p>
<p>1.   基于Operator开源产品，完全在Kubernate上运维托管。 什么是Kubernate Operator,  请<a href="https://kubernetes.io/docs/concepts/extend-kubernetes/operator/">点击</a></p>
<p>2.   支持两种Redis实例管理交付，即Redis主备和RedisCluster</p>
<p> </p>
<h1>td-redis-operator能解决什么？</h1>
<p>1.  Redis实例资源生命周期管理</p>
<p>&nbsp;&nbsp;&nbsp;   管理运维redis不同模式资源增删改整个上线下线流程</p>
<p>2.  Operator实现故障自愈</p>
<p>&nbsp;&nbsp;&nbsp;   使用Operator的informer和reconcile机制，将DBA日常运维操作编码，实现云上的故障自愈，降低DBA心智成本</p>
<p>3.  云原生</p>
<p>&nbsp;&nbsp;&nbsp;   基于K8S和容器技术，整个完全托管运行在Kubernate集群上而无需其他更多基建依赖，减少使用成本</p>
<p> </p>
<h3>关于Operator：</h3>
<p><img height="249" width="563" src="https://blog.container-solutions.com/hs-fs/hubfs/kubernetes_operators_diagram2.png?width=750&name=kubernetes_operators_diagram2.png" alt=""></p>
<p>说明： </p>
<p>   &nbsp;&nbsp;&nbsp;a.  CRD（Customer Resource Defination）定义了一个完成Redis Cluster/Standby资源对象的完整属性，所有的运维操作需要基于对该CR对象的修改</span></p>
<p>   &nbsp;&nbsp;&nbsp;b.  通过跟踪CR的变更事件来触发运维代码逻辑以及reconcile使资源状态不断向预期状态收敛  </p>
<p> </p>
<h1>相关名词解释</h1>
<p style="font-size: 14px;"> </p>
<h3 style="font-size: 14px;">CR核心对象demo</h3>
<p style="font-size: 14px;"><img alt="" src="https://github.com/tongdun/td-redis-operator/blob/gaoshengL-patch-1/2.png" height="409" width="545"></p>
<p style="font-size: 14px;"> </p>
<h3 style="font-size: 14px;">核心名词解释</h3>
<ul>
<li>Name：集群名称</li>
<li>App：关联应用</li>
<li>Dc：机房</li>
<li>Env: 部署环境</li>
<li>StorageClass: 存储类型</li>
<li>Size: 集群大小</li>
<li>Netmode: 网络访问方式</li>
<li>ProxyImage: proxy镜像</li>
</ul>
<h1>相关实现介绍</h1>
* &nbsp;&nbsp;&nbsp;[[主备实现原理]]
* &nbsp;&nbsp;&nbsp;[[集群实现原理]]