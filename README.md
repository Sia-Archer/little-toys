# Little Toys · 前端小玩意

一些可以直接试玩、也可以加到自己网页里的交互小组件。原生 JavaScript，无依赖。

## 01　圣诞雪景 · 让聊天框下雪

**滚雪球 · 扔雪球 · 堆雪人 · 放烟花**

雪落在聊天输入框上，横着一搓就能滚出雪球。往黑猫头像上一扔，它还会扔回来。

你堆好一只雪人，黑猫就挨着它再堆一只。两顶圣诞帽，一顶向左，一顶向右。**烟花一开，两只雪人会一起抬头看。**

**[在线试玩 ↗](https://sia-archer.github.io/little-toys/snow-post/)**　·　[看演示视频 ↗](https://sia-archer.github.io/little-toys/snow-post/media/demo.mp4)　·　[接入自己的聊天页](./snow-post/README.md)

<p align="center">
  <a href="https://sia-archer.github.io/little-toys/snow-post/media/demo.mp4"><img src="./snow-post/media/demo.webp" width="300" alt="雪夜来信：黑猫回扔雪球、堆雪人和放烟花，点击观看高清演示"></a>
</p>

### 试玩《雪夜来信》 · Snow Post

- **滚雪球、扔雪球**：在积雪空白处左右拖动，滚得越远，雪球越大。抓起一颗，往上或斜上方一抛，雪球会飞向黑猫的头像。
- **堆雪人**：把雪球一颗颗叠起来，第三颗放上去，雪人就戴上圣诞帽、围上红围巾了。想重新堆？在它身上横着搓一下。
- **放烟花**：点输入框旁的烟花按钮。你先放金色，黑猫再添上粉色，两种颜色一起在夜空里绽开。

给黑猫发「回扔」「堆雪人」或「放烟花」，也能让它先动手。试玩是单机演示，黑猫按预设台词回应，输入的文字不会上传。下载后打开 `snow-post/index.html` 也能离线玩。

### 想让自己的聊天框也下雪？

把 [snow.js](./snow-post/snow.js) 加到现有网页，指定聊天区、输入框和头像，就能在自己的界面里玩雪。要和朋友互扔雪球，还需接上你们已有的消息通道。[查看接入示例 →](./snow-post/README.md)

---

雪景运动的灵感来自 [WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING)，小玩意的收纳方式参考了 [fidgets](https://github.com/zziying/fidgets)。

[MIT](./LICENSE) © 2026 Sia-Archer · [雪景致谢与许可](./snow-post/NOTICE)
