---
title: '手机上搓出 iPhone 应用，真装机还得找 Mac'
linkTitle: '手机上搓出 iPhone 应'
date: 2026-12-29
lastmod: 2026-12-29
description: >-
  号称不用 Mac 就能在手机上开发 iPhone 应用，结果点开私密链接依然是浏览器网页，想真装进手机还是得乖乖找 Mac 和 Xcode 签名。 苹果花了 18 年把 iOS 开发锁死在 Mac 上，OpenAI 这次
author: '深圳砖工'
categories: ['折腾记录']
tags: ['iOS development', 'iPhone', 'Mac', 'app development', 'mobile coding', 'OpenAI']
search_keywords: ['手机上搓出 iPhone 应用，真装机还得找 Mac', 'Building an iPhone App on a Phone Still Needs a Mac to Install']
image: '/images/mobile-build-iphone-app-real-install-needs-mac/6ee50c3247043a26.webp'
---

![封面](/images/mobile-build-iphone-app-real-install-needs-mac/6ee50c3247043a26.webp)

![深圳砖工动态签名](/images/mobile-build-iphone-app-real-install-needs-mac/8fc8f497bf312472.gif)

# 手机上搓出 iPhone 应用，真装机还得找 Mac

号称不用 Mac 就能在手机上开发 iPhone 应用，结果点开私密链接依然是浏览器网页，想真装进手机还是得乖乖找 Mac 和 Xcode 签名。

## 躺着喊一嗓子，真能把 Xcode 踢出局？ {#section-1}

![图注：躺着喊一嗓子，真能把 Xcode 踢出局？](/images/mobile-build-iphone-app-real-install-needs-mac/8a97a210b823444a.webp)

苹果花了 18 年把 iOS 开发锁死在 Mac 上，OpenAI 这次刚一出手，不少人差点以为 Xcode 要领盒饭了。

OpenAI 宣布 Codex Cloud 支持 iPhone 和 iPad 应用的实时交互预览。连当年把苹果告上法庭的 Epic Games CEO、虚幻引擎创始人 Tim Sweeney 都罕见点赞。他公开表示苹果终于放行，以后每个拥有 iPhone 的孩子都能学写应用，不必先买一台昂贵的电脑。

官方演示的《Powderline》滑雪游戏也很会抓痛点。用户只说一句「给我的 iOS 游戏加个后空翻」，Codex 就自动改好代码，在界面上多出一个「Flip」按钮。觉得位置不顺手，接着提要求就能让它现场调布局。

传统开发光配环境就得守着电脑折腾半天，这回却不用提前装 Xcode，也不用家里 Mac 保持开机。目前功能已向拥有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户开放，但暂不支持 Android 和 Apple Watch。

上手路径也确实轻便。把 iPhone 上的 ChatGPT App 升到最新版，在侧边栏或 More 里的四个圆圈图标找到 Codex。新建任务时选中 Cloud 下的 Default environment，别选自己的 Mac，就能直接生成可交互预览，还能关联 GitHub 仓库接着写老项目。

单看这套操作，**在微信群里随口提需求**，后台当场就能把原型端上来，确实有种“甲方梦中情工具”的架势。

## 折腾半天点开链接，怎么还是个网页？ {#section-2}

![图注：折腾半天点开链接，怎么还是个网页？](/images/mobile-build-iphone-app-real-install-needs-mac/dc908791df4ac333.webp)

演示视频里丝滑得像魔法，真到自己手里交作业时，不少人点开链接当场就得沉默两秒。

爱范儿实测发现，Codex 跑完任务后只返回一个私密链接，点开时还可能先弹出一道重新登录的门槛。更让人血压微升的是，折腾一圈，手机屏幕上打开的依然是个浏览器网页。

既然最后还是网页，这和随便找个 AI 搓一个前端页面有什么区别？答案藏在代码底子里。Codex 生成的不是普通网页代码，而是一套能继续放进 Xcode 开发的 SwiftUI 源代码。

只是翻开 OpenAI 官方文档，很快就会撞上一行硬约束：**浏览器预览仅支持部分功能**。想把代码真正变成原生 App 装进自己的 iPhone，构建、签名、安装这三道手续一个都逃不掉，依然得老老实实请出 Mac 和 Xcode。

预览区本身也还带着浓浓的毛坯房气息。以往开发者装一套 Xcode 和各版本模拟器，电脑硬盘虽然肉疼，但能换来极细的还原度。拿 iPhone Duo 来说，Xcode 就提供展开、折叠、半折叠和屏幕旋转等 6 种显示状态；Codex 虽然也配了设备切换和折叠预览，实测界面却显得相当粗糙。

爱范儿直言，**一半移动端套壳工具要凉**，可真指望它把桌面端 Xcode 踢出群聊，眼下还差着十万八千里。

## 云端没放 Mac，省下的算力账算在谁头上？ {#section-3}

![图注：云端没放 Mac，省下的算力账算在谁头上？](/images/mobile-build-iphone-app-real-install-needs-mac/5bc990cff6b40a40.webp)

画面看着像原生应用，点起来却总隔着一层磨砂玻璃，这背后的技术底牌很快被开发者扒了个底朝天。

有开发者测试后发现，OpenAI 压根没在云端架设真正的 iOS 模拟器。它没有把真机画面串流到手机上，而是**用 Linux 虚拟机跑编译**——直接把 Swift 代码转成 WebAssembly，塞进浏览器里硬撑场面。

这条技术路线很省钱，却也留下了一个扎心的工程盲区。哪怕浏览器里的按钮点得飞起，你依然无法确定这套「iPhone App」放到真正的 iOS 系统和真机硬件上，到底能不能正常跑起来。

面对质疑，Codex 负责人在帖子底下回应得倒是坦诚。他直言这是一次低调的发布，后续还会持续改进；以目前的用户规模，OpenAI 还没法给每个人配一台云端 Mac。

这笔机房算力账其实一算就明。Linux 虚拟机按需启停、弹性极高，成本完全可控；而 Mac 硬件受限于授权和部署成本，真要给全球用户人手一台云端 Mac，连财大气粗的 OpenAI 都得先捂紧钱包。

于是这个新功能就卡在了一个尴尬的夹层里。只想随手做个小工具的普通人，直接用 AI 写个 PWA 网页添加到手机桌面，反而能长期顺手使用；专业开发者真要打磨上架，又根本绕不开 Xcode 的完整环境。**云端省下的算力账，最后全记在了用户桌上的那台电脑上。**

## 只取悦一个人的软件，各家都在怎么抢入口？ {#section-4}

![图注：只取悦一个人的软件，各家都在怎么抢入口？](/images/mobile-build-iphone-app-real-install-needs-mac/79f1cd1f74bef13d.webp)

OpenAI 选了轻装上阵的网页预览，手里攥着不同牌面的对手，却在顺着另一条路抢占“装机最后一公里”。

Anthropic 走的是原生硬核路线。它给 Claude Code 桌面端加上了 iOS Simulator 功能，让 AI 自己编译应用、点按钮、截图查错并改代码。它调用的是货真价实的苹果官方模拟器，代价也很干脆：用户桌面上必须先摆着一台装好 Xcode 的 Mac。两周前，Claude 还顺手上线了自然语言生成桌面小组件的功能，覆盖 iPhone、iPad 和 Android，把关心的数据、日程或待办直接摆上桌面。

手握 Android 生态的 Google 则显得更没有包袱。今年 5 月 Google AI Studio 已支持生成原生 Android 应用，上个月又补齐了数据库和用户登录能力。更绝的是安装通道：用户不用掏 25 美元注册正式开发者账号，也不用自己折腾 APK 安装包，免费建个非专业账号就能把 App 放进 Google Play 个人内容库直接下载，改完代码还能自动推送更新。当然，这些应用只对自己可见，目前也仅在美国向符合条件的成年用户开放。

硬件端甚至出现了更激进的“掀桌子”玩家。售价 99 美元的 Violet Phone 干脆砍掉了传统应用商店，出厂只预装 6 款开源应用，其中就包括负责 AI 编程的 Violet Agent。缺计算器、计时器或小游戏都能现场现做，连部分系统功能也能改，不过现阶段它依然要借 Mac 完成开发和安装。

Violet Phone 选择取消应用商店，Google 却在商店里增设个人内容库，两个看似相反的动作背后藏着同一个判断：**未来会有越来越多的软件，只打算服务一个人**。

2008 年苹果推出 App Store，靠的是把软件卖给亿万用户才能回本。18 年后，AI 把开发成本压低到个人也愿意为自己买单——在网上下软件、注册、试用的工夫，已经够让 AI 现搓一个只取悦自己的小工具。当软件步入“Made for Me, Made by Me”的时代，谁能先打通安装和更新的闭环，谁才算真正握住了下一张门票。

## 深圳砖工点评 {#section-5}

用 Linux 虚拟机将 Swift 编译成 WebAssembly 跑在浏览器里，OpenAI 确实压低了云端算力开销，却把真机兼容性校验与签名打包留给了用户自备的电脑。对专业 iOS 研发来说，它眼下只算随手改 UI 的草稿本；对没有 Mac 的普通人而言，缺了装机通道，代码依然只是网页里的预览画面。

这项更新的真实价值，在于把 SwiftUI 原型创作装进了手机聊天框，让 GitHub 现有项目多了一个随时验证想法的入口。桌面端开发门槛是否真的被拆掉，不看演示里加了几个按钮，而看云端何时能提供真机环境校验，以及用户能否跳过 Xcode 直接完成安装。

> 参考来源：[爱范儿](https://www.ifanr.com/1705161)

> 本文内容基于公开资料借助 AI 辅助整理，经作者复核编辑，仅供参考，不构成投资或决策建议。

---

### 关于作者 {#section-6}

**深圳砖工（Brick Worker）**
坐标深圳的技术折腾者，平时写代码做小工具，顺手把热闹新闻里没说透的账算清楚。

*   **微信公众号**：深圳砖工
*   **B 站**：[深圳砖工的 B 站空间](https://space.bilibili.com/1064646720)
*   **知乎**：[深圳砖工](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**：[linhong-cn](https://github.com/linhong-cn)
*   **个人主页**：[linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/mobile-build-iphone-app-real-install-needs-mac/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
