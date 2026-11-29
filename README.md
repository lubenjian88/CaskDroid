# CaskDroid

列表滚动入场动画 · Android LSPosed 模块（Cask 3 的 Android 移植）

## 功能

- **16 种入场样式**：淡入、翻转、弹跳、颜色交替、颜色持续、交错、螺旋、旋转、缩放、降落、延伸、滑动、摇晃、摆动、抖动
- **4×4 网格预览**：点一下就在格子里播放真实动画
- **可调时长**：100–1250 ms，拖动气泡显示变化量，越界橡皮筋回弹
- **首屏也动画**：关闭时只有滚动中新出现的条目才播
- **Miuix 风格界面**：黑白灰配色、24dp 大圆角、自绘开关与参数调节条、深浅色双套

## 安装

1. 从 [Releases](https://github.com/lubenjian88/CaskDroid/releases) 下载最新 APK 并安装
2. 打开 LSPosed，进入「模块」页启用 CaskDroid
3. 勾选作用域。推荐先勾 2–3 个验证：设置、微信、QQ
4. 强制停止目标应用（设置 → 应用 → 强行停止）后重新打开

作用域建议：先勾少量应用验证效果，再勾「系统应用」覆盖设置与系统界面，最后按需勾「所有应用」。银行、支付、游戏类建议单独取消勾选——带 Xposed 检测的应用可能闪退。

## 要求

- Android 8.1 及以上（minSdk 26）
- LSPosed（Zygisk / KernelSU / APatch 任一方案）
- 模块 APK 只需普通权限，不需要系统签名

## 覆盖范围

**能覆盖**：RecyclerView（微信、淘宝、知乎等主流应用列表）、ListView / GridView、ViewPager2、系统设置与 SystemUI（需勾「系统应用」）。

**覆盖不到**：Jetpack Compose（`LazyColumn`）、Flutter、React Native、WebView 内部滚动、游戏与视频的 SurfaceView 自绘、Canvas 自绘列表、Launcher 桌面网格。这些场景的 item 不是 View，没有可 hook 的上屏时机。

按应用数量估算，实际覆盖约 60–75%。

> **不保证所有软件都有效果。** 列表实现方式千差万别，同一个应用的不同页面也可能一部分生效一部分不生效。装完先在自己常用的应用里试，能生效再勾「所有应用」。

## 已知限制

- **MIUI 设置的分组卡片背景不跟随动画**：卡片白底由 `miuix.recyclerview.card.CardItemDecoration` 按分组绘制，item 自身背景是全透明，装饰器只读布局位置，对 View 的 alpha / translationY / scale 完全不感知。这是分组卡片与逐行动画的粒度冲突，不是实现缺陷。
- 螺旋、翻转这类 3D 样式在某些 ROM 上可能出现短暂的镜像中间态，属于 `rotationY` 的正常表现。
- 换签名重新编译后需清除应用数据，否则签名一致性校验会拒绝启动。

## 验证环境

Xiaomi 13（fuxi）/ Android 17 / KernelSU + LSPosed 2.2.1（API 102）。

## 反馈

- QQ 群：https://qm.qq.com/q/nOTV0LYVfG
- 酷安：https://www.coolapk.com/u/25714013
- 抖音：https://v.douyin.com/7IfRQAa4kos/

## 支持

如果这个模块帮到你，可以请我喝个水：

<p align="center">
  <img src="reward_qr.png" width="260" alt="赞赏码">
</p>

---

作者：7513（[@lubenjian88](https://github.com/lubenjian88)）
