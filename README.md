# Little Toys · 前端小玩意

作者：[Sia-Archer](https://github.com/Sia-Archer) · [使用许可](#使用许可)

一些可以直接试玩、也可以加到自己网页里的交互小组件。原生 JavaScript，无依赖。

## 01　圣诞雪景 · 让聊天框下雪

**滚雪球 · 扔雪球 · 堆雪人 · 放烟花**

雪落在聊天输入框上，横着一搓就能滚出雪球。往黑猫头像上一扔，它还会扔回来。

你堆好一只雪人，黑猫就挨着它再堆一只。两顶圣诞帽，一顶向左，一顶向右。**烟花一开，两只雪人会一起抬头看。**

**[在线试玩 ↗](https://sia-archer.github.io/little-toys/snow-post/)**　·　[看演示视频 ↗](https://sia-archer.github.io/little-toys/snow-post/media/demo.mp4?v=window-1)　·　[接入网页或 AI 聊天](./snow-post/README.md)

<p align="center">
  <a href="https://sia-archer.github.io/little-toys/snow-post/media/demo.mp4?v=window-1"><img src="./snow-post/media/demo.webp?v=window-1" width="300" alt="雪夜来信：黑猫回扔雪球、堆雪人和放烟花，点击观看高清演示"></a>
</p>

### 雪夜来信 · 最近更新

- **圣诞树和雪窗**：桌面端是缩到 80% 的小手机，手机上直接铺满屏幕。消息可以从玻璃按钮和输入框下方滚过，雪人还站在输入框上。
- **和黑猫一起玩**：点「＋」请黑猫回扔、堆雪人或放烟花。想自己动手，点旁边的雪人和烟花图标，或者直接拖动雪球。
- **雪人会眨眼了**：第三颗雪球落稳，小脑袋带着帽子轻轻晃一下，再眨眨眼。黑猫堆的那只也会。
- **烟花会照亮雪人**：两只一起抬头，烟花绽开时，脸和肚子映上一层暖金色，再慢慢变回雪白。
- **积雪会留下滚痕**：新搓的球和现成的球都能沿着输入框滚。滚过的地方会变薄，飘下来的雪花会把它慢慢填平。

已经接入？雪窗和玻璃控件属于试玩页，不会改变你自己的聊天 UI。更新特效只需替换 [snow.js](./snow-post/snow.js) 并重新部署，原有挂载方式和聊天事件不变。

### 试玩《雪夜来信》 · Snow Post

- **滚雪球、扔雪球**：在积雪空白处左右拖动，滚得越远，雪球越大。抓起一颗，往上或斜上方一抛，雪球会飞向黑猫的头像。
- **堆雪人**：把雪球一颗颗叠起来，第三颗放上去，雪人就戴上圣诞帽、围上红围巾了。想重新堆？在它身上横着搓一下。
- **放烟花**：点输入框旁的烟花按钮。你先放金色，黑猫再添上粉色，两种颜色一起在夜空里绽开。

给黑猫发「回扔」「堆雪人」或「放烟花」，也能让它先动手。试玩是单机演示，黑猫按预设台词回应，输入的文字不会上传。麦克风和通话图标仅作展示，不会录音或拨号。下载后打开 `snow-post/index.html` 也能离线玩。

### 想让自己的聊天框也下雪？

只需引入 [snow.js](./snow-post/snow.js)，指定聊天区、输入框和头像。想让朋友或 AI 回扔雪球，还要用你自己的聊天通道收发动作。[查看接入分工和代码示例 →](./snow-post/README.md)

---

雪景运动的灵感来自 [WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING)，小玩意的收纳方式参考了 [fidgets](https://github.com/zziying/fidgets)。

## 使用许可

- **后续新增原创内容**：个人非商业使用、修改和分享请保留作者、作品名、来源和许可；商用须事先取得书面授权。详见[个人非商业使用许可](./LICENSE)。
- **已发布的雪景**：[11e6d6b](https://github.com/Sia-Archer/little-toys/tree/11e6d6bb619841dcac0b8eebedc2b2b9c083e3f6) 及此前按 [MIT](./LICENSE-MIT) 发布的内容仍按原许可使用。本次仅补署名和许可说明，原有雪景特效不变。
- **第三方内容**：请保留[雪景致谢与许可](./snow-post/NOTICE)。

署名示例：[雪夜来信 · Snow Post](https://github.com/Sia-Archer/little-toys/tree/main/snow-post) — Sia-Archer
