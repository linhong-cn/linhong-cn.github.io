---
title: 'M4 Max 跑 Linux 续航是 macOS 的 2.8 倍？别急，原始数据里藏了三个猫腻'
linkTitle: 'Linux续航缩水猫腻'
date: 2026-12-28
lastmod: 2026-12-28
description: >-
  拆解 M4 Max MacBook Pro 运行 Linux 的续航测试数据，还原被标题党放大的「2.8 倍」真相与三个关键测试条件。
author: '深圳砖工'
categories: ['折腾记录']
tags: ['M4 Max', 'MacBook Pro', 'Linux', 'Aurora Silicon', '续航测试', 'macOS']
search_keywords: ['M4 Max Linux battery life', 'MacBook Pro Linux续航', 'Aurora Silicon', 'Linux macOS battery comparison', '苹果芯片Linux移植', 'macOS battery optimization']
image: '/images/m4-max-linux-battery-caveats/50ca70bd10df5bb7.webp'
---

![封面](/images/m4-max-linux-battery-caveats/50ca70bd10df5bb7.webp)

*别被标题忽悠了！M4 Max跑Linux续航是macOS的2.8倍？扒完原始数据我笑了*

![深圳砖工动态签名](/images/m4-max-linux-battery-caveats/44e67e96c92d9cf9.gif)
这两天，科技圈被一条极具煽动性的消息刷屏了：**“M4 Max在Linux下的续航，最高可达macOS的2.8倍！”**

看到这种标题，果粉估计血压瞬间拉满，Linux极客估计已经准备好格式化硬盘了。毕竟苹果最引以为傲的护城河就是“软硬件深度整合”，如果连自家芯片的功耗优化都被开源社区按在地上摩擦，那库克真该连夜开会了。

但本着“凡事看原始数据、不吃二手瓜”的原则，我把外网（Hacker News 和原始测试报告）翻了个底朝天。结论先放这儿：**技术突破是真的牛，但“比macOS强2.8倍”纯属传歪了的标题党。**

---

### 一、先纠偏：2.8倍到底是谁跟谁比？ {#section-1}

<figure><img loading="lazy" src="/images/m4-max-linux-battery-caveats/d0a2170edaa1dd4a.webp" alt="先纠偏：2.8倍到底是谁跟谁比？"><figcaption>图注：先纠偏：2.8倍到底是谁跟谁比？</figcaption></figure>

这个数据出自开发者 AxxzyWasTaken 针对 Aurora Silicon（面向苹果芯片的 Linux 移植项目）发布的一份测试报告，测试机型是一台 16 英寸的 M4 Max MacBook Pro。

划重点：**所谓的“最高2.8倍”，对比的是“Linux打完18项省电补丁后”与“Linux打补丁前”的自身差距，而不是 Linux 吊打 macOS。**

先看这份让外网炸锅的 5 项场景功耗对比表：

| 测试场景 | 修复前功耗 | 修复后功耗 | 功耗降幅 | 估算续航变化 |
| :--- | :---: | :---: | :---: | :---: |
| **静态待机 (Static idle)** | 3.49 W | 2.38 W | -32% | 28.5h → 41.9h |
| **轻度桌面操作 (60Hz)** | 5.50 W | 3.04 W | -45% | 18.1h → 32.7h |
| **窗口化 1080p60 视频** | 8.83 W | 3.16 W | -64% | 11.3h → 31.6h |
| **浏览器 1080p60 视频** | 8.50 W | 3.56 W | -58% | 11.7h → 28.0h |
| **120fps 连续滚动** | 15.50 W | 5.71 W | -63% | 6.4h → 17.5h |

可以看到，最夸张的“2.8倍”出现在窗口化播放 1080p60 视频（mpv）场景下：功耗从 8.83W 暴跌至 3.16W，估算续航从 11.3 小时飙升到 31.6 小时。

那跟 macOS 比到底怎么样？报告里确实测了 macOS 的静态待机功耗：**4.78W**。对比 Linux 优化后的 **2.38W**，Linux 在静态待机下的耗电量确实只有 macOS 的一半左右。传着传着，就被某些自媒体把“2.8倍”和“吊打macOS”强行缝合到了一起。

---

### 二、剥开“41.9小时”的滤镜：三个不得不提的测试猫腻 {#section-2}

<figure><img loading="lazy" src="/images/m4-max-linux-battery-caveats/f7f85a38bc284faa.webp" alt="近乎全黑的屏幕亮度造出夸张续航"><figcaption>图注：近乎全黑的屏幕亮度造出夸张续航</figcaption></figure>

即便不谈标题党，光看“待机 41.9 小时、看视频 31.6 小时”这两个数字，也足够让人怀疑人生。但只要仔细看测试条件，就会发现这里面藏着不少“实验室魔法”：

1. **极暗屏幕下的“倍率魔术”**
   测试时的屏幕亮度被设在了 `30/1000`。这是什么概念？基本是黑灯瞎火里勉强能看清字的亮度，此时背光功耗只有区区 0.34W。一旦回到正常室内亮度（假设背光增加 5W 功耗），分母变大后，原本 2.8 倍的视频续航差距会瞬间缩水到 1.7 倍，静态待机的提升也会跌到 1.15 倍。
2. **12秒数据外推40小时**
   Hacker News 上有眼尖的开发者扒出，这份报告的功耗数据是通过“2Hz 频率采样 12 秒”取稳态平均值，然后直接拿电池容量除以功耗，算出来的理论续航。拿 12 秒的瞬时表现去外推几十个小时的真实续航，只能说“仅供参考”。
3. **“裸奔”Linux 对比“全副武装”macOS**
   为什么 macOS 静态待机要吃掉 4.78W？因为它在后台默默跑着 Spotlight 索引、iCloud 同步、系统级安全模块等一大堆全家桶服务。而测试用的极简 Linux 桌面几乎处于“裸奔”状态，关掉后台自然省电。如果把 macOS 切到低电量模式，两者的差距远没有账面上那么悬殊。

---

### 三、泼完冷水说真话：这次突破到底牛在哪？ {#section-3}

<figure><img loading="lazy" src="/images/m4-max-linux-battery-caveats/bcaec50224f3d72a.webp" alt="泼完冷水说真话：这次突破到底牛在哪？"><figcaption>图注：泼完冷水说真话：这次突破到底牛在哪？</figcaption></figure>

吐槽完测试水分，我们必须客观看待这次更新的含金量——**它确实是苹果芯片运行 Linux 的一次里程碑。**

过去大家调侃在 MacBook 上装 Linux 是“买最好的硬件，享最烂的续航”。但这次的 18 项底层修复，直接打通了任督二脉：

* **硬件级视频合成**：把窗口视频帧直接路由到显示硬件底层（underlay），绕开了高耗电的常规渲染路径，硬生生砍掉了 64% 的功耗。
* **满血性能不打折**：在大幅拉低功耗的同时，GPU 从深度休眠唤醒仅需 0.68 毫秒，3D 性能测试（glmark2）帧率 **0% 损失**。
* **AI 逆向驱动的威力**：更耐人寻味的是，社区透露 Aurora 团队大量借助了 AI 工具来逆向工程 macOS 的官方驱动，并将其适配到 Linux 上。虽然老派极客对“AI 写底层驱动”的代码质量和稳定性依然保持警惕，但不可否认，AI 正在把原本需要几年才能啃下来的硬件适配周期，压缩到了几个月。

---

### 写在最后 {#section-4}

<figure><img loading="lazy" src="/images/m4-max-linux-battery-caveats/81f838c0c82dbd13.webp" alt="别急着刷系统，够用才是最好的开发机"><figcaption>图注：别急着刷系统，够用才是最好的开发机</figcaption></figure>

对于普通用户来说，大可不必看着“31.6小时”的数据就冲动给 MacBook 刷 Linux——你依然要面对专业软件生态缺失、部分外设和雷电接口兼容性待完善等现实问题。

但对于重度依赖 Linux 环境的开发者而言，这绝对是个好消息。Linux 在 MacBook 上不需要真的在续航上“吊打” macOS，**只要它不再“尿崩”**，苹果顶级的硬件模具加上自由度拉满的 Linux 系统，就已经足够让它成为目前市面上最香的开发机之一了。

---

**作者：深圳砖工**
* B站：[深圳砖工](https://space.bilibili.com/1064646720)
* 知乎：[深圳砖工](https://www.zhihu.com/people/szbrickworker)
* GitHub：[Brick Worker](https://github.com/linhong-cn)
* 微信公众号：深圳砖工 (`sz_brickwork`)
