# Snow Post · 给现有聊天前端加上圣诞雪景

作者：[Sia-Archer](https://github.com/Sia-Archer) · [署名与许可](#许可)

在输入框上滚雪球，扔向对方头像，堆雪人、放烟花。你可以只装本地特效，也可以让聊天另一端的人或 AI 回扔雪球、送雪人、和你一起放烟花。

**只需引入 [snow.js](./snow.js)**（原生 JavaScript + Canvas，无依赖）。[黑猫试玩](https://sia-archer.github.io/little-toys/snow-post/) 的 [index.html](./index.html) 是参考实现，里面的聊天 UI、固定台词和自动回扔都不需要搬进你的项目。

## 哪些已经做好，哪些要自己接？

|  | Snow Post 已提供 | 你的前端或后端负责 |
| --- | --- | --- |
| 聊天界面 | 绘制落雪和积雪，随容器尺寸调整 | 指定聊天区、输入框外壳和双方头像；保留自己的背景和消息 UI |
| 本地操作 | 滚、抛、叠三颗成雪人、横搓拆开；烟花升空时雪人会抬头 | 把自己的烟花、雪人按钮绑定到组件；手势无需另写 |
| 双向互动 | 抛出动作事件，播放对方的雪球、雪人和烟花 | 用现有聊天通道收发动作，区分会话、发送者和重复消息 |
| AI 互动 | 和真人共用同一组动作接口 | 将事件传给模型，定义可选动作，解析模型回复或工具调用，显示文字气泡 |

**只做前两行就能在本机玩。** 组件不读取聊天内容，也不主动联网。只引入脚本不会通知对方，更不会自动调用模型。

## 1. 把雪挂到现有聊天页

把 `snow.js` 放到项目的静态资源目录，用普通脚本加载（例如 `<script src="/snow.js"></script>`，路径按部署位置调整）。在聊天页挂载完成、能量到尺寸后运行下面的代码。**选择器换成你自己的**，不要再建一套聊天界面。

~~~js
function mountSnow(root, sendAction = () => {}) {
  return window.SnowPost({
    root,                                         // 聊天区外壳，不是滚动的消息列表
    ledge: root.querySelector('.composer'),        // 输入框外壳，雪会积在它上面
    target: '.message.other .avatar',              // 对方头像
    replyTarget: '.message.mine .avatar',          // 自己的头像
    onEvent: sendAction,                           // 'snowball' 或 'firework'
    onBuild() { sendAction('snowman') }           // 堆雪人走单独的回调
  })
}

const snow = mountSnow(document.querySelector('.chat-page'))
~~~

- **布局**：`root` 和 `ledge` 是 DOM 元素。外壳要有实际宽高并建立定位上下文（如 `position: relative`），输入框外壳放在里面，上方留约 100px 给雪人。只让内部消息列表滚动。
- **缩放外壳（可选）**：试玩页在桌面端把整个场景等比缩到 80%，因此同时传入 `displayScale: () => 0.8`，让拖动位置和头像对齐。比例随窗口变化时，函数需返回当前比例。没有对整个场景做 CSS 缩放就不用传，也不需要读取浏览器缩放倍数。
- **给雪人留位置（可选）**：`onFiguresChange(visible)` 在第一只雪人出现、最后一只散开时通知页面。可以只调整消息列表的底部内边距，不必缩短滚动区域。
- **输入框升降**：输入框上沿相对聊天区上下移动约 10px 时，停着的雪球会碎开，落回雪沿后还能重新滚。堆好的雪人和飞出去的球不受影响，也不会发送消息。[试玩页](https://sia-archer.github.io/little-toys/snow-post/) 点输入框就能看到；接入你的网站时沿用你自己的升降效果，组件不会移动输入框。
- **头像**：推荐传相对于 `root` 的选择器，也支持元素、元素集合或返回它们的函数。组件在飞行时重新寻找可见头像；头像滚出屏幕或没有头像时，雪球落到聊天区对应一侧。想让被砸中的头像晃动，可在配置里用 `onImpact(element, incoming)` 加自己的动画，注意 element 可能为 null。
- **按钮**：把 `snow.fire()` 绑到放烟花，`snow.toggle()` 绑到一键堆好或拆开。只想手动堆就不用加雪人按钮。`snow.scatter()` 拆开自己的雪人，`snow.reset()` 重铺雪地。
- **页面切换**：只初始化一次。组件会跟随输入框的位置和尺寸，也可调用 `snow.refresh()` 立即对齐。离开会话时解绑自己的事件、取消订阅并调用 `snow.destroy()`。

## 2. 接上对方：只传动作，不传坐标

沿用你已有的消息通道。**发出去**时把动作交给聊天系统；**收到对方动作**时调用 `snow.receive(action)`，它只播放，不会再触发发送。

| 动作 | 本地什么时候通知你 | 对方的动作怎么播 |
| --- | --- | --- |
| `snowball` | 雪球飞到目标时触发 `onEvent('snowball')` | `snow.receive('snowball')` 从对方头像飞向自己 |
| `snowman` | 自己堆好且场上还没有对方的雪人时触发 `onBuild()` | `snow.receive('snowman')` 逐颗堆起另一只；已有则重播，没空位返回 false |
| `firework` | 调用 `snow.fire()` 时触发 `onEvent('firework')` | `snow.receive('firework')` 放粉色烟花；自己刚放过金色且未合放时，60 秒内可金粉合放 |

`snow.fire('rose')` 和收到对方烟花的效果相同，不触发发送。可用 `snow.hasLocal` / `snow.hasGuest` 判断双方的雪人是否在场。

下面是**对接示例**。保留上面的 `mountSnow` 函数，**替换最后一行初始化**，不要再挂第二层雪。`chat` 代表你项目的聊天接口，`send` 和 `onPeerEvent` 需换成你自己的发送、订阅方法，不是组件自带的 API。

~~~js
const snow = mountSnow(document.querySelector('.chat-page'), action => {
  chat.send({ type: 'snow-post', action })
})

// 只传入当前会话、来自对方、已去重的实时事件
const unsubscribe = chat.onPeerEvent(event => {
  if (event.type !== 'snow-post') return
  if (['snowball', 'snowman', 'firework'].includes(event.action)) {
    snow.receive(event.action)
  }
})

// 离开会话时调用
function unmountSnow() {
  unsubscribe()
  snow.destroy()
}
~~~

动作放在消息元数据或独立事件里都行。不要把自己的发送回显、历史记录、流式增量当作对方的新动作。**不要复制试玩页里的定时回扔**，否则对方没回应也会飞回来一颗球。

## 3. 如果对面是 AI

以扔雪球为例，前端的收发接口不用换。需要给你现有的 AI 聊天链路补上两件事：

1. **让 AI 知道发生了什么。** 收到 `{"type":"snow-post","action":"snowball"}`，在当前会话里告诉模型「对方向你扔了一颗雪球」。同理，`snowman` 表示对方堆好了雪人，`firework` 表示对方放了烟花。
2. **让 AI 自己选动作。** 在结构化回复里加可选的 `action`，或提供一个动作工具。允许 `snowball`、`snowman`、`firework`，也允许不做动作。你自己的服务把选中的动作转成上面的事件发回前端，文字仍走原来的气泡。

例如模型返回 `{"text":"别躲！","action":"snowball"}`，给用户显示「别躲！」，同时投递一次 `{"type":"snow-post","action":"snowball"}`。如果只回「这颗雪球好凉」，就只显示文字。**不要按正文关键词触发动画，也不要把动作从工具和最终回复各发一次。**

### 接好后怎么检查？

- 本地扔一颗，确认只发出一次 `snowball`。对方不回应时，不应该有回球。
- 在已初始化的作用域单独调用 `snow.receive('snowball')`。能看到来球但真实聊天没反应，先查对方动作有没有送到当前会话；手动调用也看不到，再查挂载时机、容器尺寸和层级。
- 自己先堆一只，再接收 `snowman`，有空位时应出现两只。自己先放烟花，再接收 `firework`，应能看到金粉合放。

## 许可

目前的 [snow.js](./snow.js) 沿用已按 [MIT](../LICENSE-MIT) 发布的特效实现。单独下载时，文件头已包含作者、来源和完整 MIT 声明。打包或压缩后分发时，请保留版权及许可声明，可随包附在许可文件中。

落雪的分层运动参考 [WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING)，详见 [NOTICE](./NOTICE)。

后续新增原创内容依[个人非商业使用许可](../LICENSE)提供，须保留署名和来源，商用须另获书面授权。旧版 MIT 不变。

署名示例：Snow Post · Sia-Archer — https://github.com/Sia-Archer/little-toys
