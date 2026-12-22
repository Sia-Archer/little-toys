# 雪夜来信 · Snow Post

给聊天框铺一点可以玩的雪。浏览器原生 JavaScript + Canvas，无依赖，不需要构建。

## 先玩

保持本目录内的文件在一起，直接打开 [index.html](./index.html)。也可以把两个文件按原路径放在同一个静态站点下。

- 从雪沿的空白处横拖，滚出小球。拿住一颗往上或斜上方抛。也可以提起足够高再松手，不要求末尾速度。
- 把小球放到另一颗的顶上再松手。上球能拿下来，第三颗放上去才长出雪人。
- 在雪人身上横搓可以拆开。左上角重新铺雪，底部按钮一键堆雪人、放烟花。
- 演示中的猫会自动回球、回一轮烟花。在输入框发送「回扔」「堆雪人」「放烟花」，黑猫会用固定台词回复并表演相应动作。底栏按钮代表你自己。输入文字只在本页显示，不存储、不上传。没有登录、统计、外链素材或聊天后端。

## 用在自己的页面

只需要 [snow.js](./snow.js)。聊天容器要有确定的尺寸并设置 position: relative，输入框外壳要在容器内，最好在输入框上方留约 100px 给雪人。示例：

~~~html
<section id="chat" style="position:relative;height:75vh;background:#263858">
  <span id="buddy" style="position:absolute;left:20px;top:30px">🐈</span>
  <span id="me" style="position:absolute;right:20px;top:100px">🐇</span>
  <div id="composer" style="position:absolute;bottom:24px;left:16px;right:16px;border-radius:22px;background:white;padding:16px">
    <button id="spark">放烟花</button>
    <input placeholder="打个招呼">
  </div>
</section>
<script src="./snow.js"></script>
<script>
  const snow = SnowPost({
    root: document.querySelector('#chat'),
    ledge: document.querySelector('#composer'),
    target: document.querySelector('#buddy'), // 对方头像
    replyTarget: document.querySelector('#me'), // 自己的头像
    // skyTop: () => 240, // 可选，聊天容器内留给消息的高度（像素）
    onEvent(type) {
      // 仅发出 snowball（命中时）、firework（按下时）
      // 这里接你自己的消息通道。组件不读取输入内容或发送网络请求。
      console.log(type)
    }
  })
  document.querySelector('#spark').onclick = () => snow.fire()
</script>
~~~

| 调用 | 效果 |
| --- | --- |
| snow.receive('snowball') | 从对方头像扔到自己头像，不触发发送 |
| snow.receive('firework') | 对方单独放粉色；自己刚放过金色（60 秒内）则金粉合放。不再触发发送 |
| snow.fire('rose') | 只放粉色烟花，不发送 |
| snow.receive('snowman') | 有空位时堆一只独立的雪人，返回是否成功 |
| snow.toggle() / snow.scatter() | 一键堆好或拆开 / 单独拆开 |
| snow.reset() | 重置积雪和小球 |
| snow.refresh() | 容器大小变化会自动重算；输入框只改变位置时手动调用 |
| snow.destroy() | 卸载页面前清理动画、观察器、交互层 |

target 和 replyTarget 都可传单个元素、容器内的 CSS 选择器、元素集合，或返回它们的函数。推荐选择器，例如 target: ".other .avatar", replyTarget: ".mine .avatar"。飞行时重新取可见头像；被裁切、滚走、隐藏或缺少头像时，去球和来球分别落到聊天区左侧 34% 和右侧 62% 高度附近，不砸输入框。

onImpact(element, incoming) 接收被击中头像（无头像时为 null）和是否来球；onBuild() 在本地完成雪人且还没收到对方雪人时触发。台词、自动回球和另一只雪人只在演示页处理，不向外发送消息。

别把演示页面的定时回球逻辑一起接进真实聊天。来球只交给 receive，不要把自己发出去的消息再回送给自己。

## 许可

[MIT](../LICENSE) · Sia-Archer。雪花的分层运动参考 [WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING)。分发时请一并保留许可与 [NOTICE](./NOTICE)。
