<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">
<h1>简介</h1>
<p> 总的来说td-redis-operator是根据同盾自身Rdis运维经验提炼出的Redis Operator，以下是Operator的简明逻辑</p>
<p><img height="249" width="563" src="https://blog.container-solutions.com/hs-fs/hubfs/kubernetes_operators_diagram2.png?width=750&name=kubernetes_operators_diagram2.png" alt=""></p>
<ol>
<p>Redis Operator由以下核心机制实现</p>
<li>CRD充分提供用户类似于面向对象编程方式来定义自己在kubernetes上的实体管理对象。</li>
<li>注册对象变更发现机制，所有Redis CR对象的变更会被发现而做出对Redis资源的对应调整。</li>
<li>reconcile机制保证期望状态和最终状态不一致的情况下不断重试最终收敛到保持一致。</li>
</ol>