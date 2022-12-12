<div class="blog_content">
    <div style="font-size: 14px;" class="iteye-blog-content-contain">
<h1>简介</h1>
<p> 在td-redis-operator早期版本中，资源的创建还是依赖手动后台提交CR去创建资源，这需要用户具备一定的K8S技术知识储备。为了进一步降低operator的使用心智负担，在这个版本中集成Web管理界面</p>
<p><img height="500" width="900" src="https://github.com/tongdun/td-redis-operator/blob/main/docs/imgs/td-redis-operator-ui-main.png" alt=""></p>
<ol>
<p>Web manager设计思路</p>
<li>在operator的基础上新增manager服务和web ui。Admin负责暴露操作CR对象接口，Web UI为前端服务</li>
<li>极致轻量级部署方式，Web部署只依赖K8S而不依赖任何其他组件，提供最核心的功能</li>
</ol>