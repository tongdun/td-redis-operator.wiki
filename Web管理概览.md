<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">
<h1>简介</h1>
<p> 在td-redis-operator早期版本中，资源的创建还是依赖手动后台提交CR去创建资源，这需要用户具备一定的K8S技术知识储备。为了进一步降低operator的使用心智负担，在这个版本中集成Web管理界面</p>
<p><img height="249" width="563" src="[td-redis-operator-ui-main.png](https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-main.png)" alt=""></p>
<ol>
<p>Redis Operator由以下核心机制实现</p>
<li>CRD充分提供用户类似于面向对象编程方式来定义自己在kubernetes上的实体管理对象</li>
<li>注册对象变更发现机制，所有Redis CR对象的变更会被发现而做出对Redis资源的对应调整</li>
<li>reconcile机制保证期望状态和最终状态不一致的情况下不断重试最终收敛到保持一致</li>
</ol>