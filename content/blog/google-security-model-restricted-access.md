---
title: '谷歌新安全模型挖出140个漏洞，却只给审核伙伴用'
linkTitle: '谷歌安全模型限审核伙伴'
date: 2026-12-17
lastmod: 2026-12-17
description: >-
  谷歌发布安全模型 Gemini Titanium，可自主发现漏洞并写补丁，仅向审核伙伴交付。
author: '深圳砖工'
categories: ['折腾记录']
tags: ['Gemini Titanium', '网络安全', '漏洞挖掘', '谷歌', 'Chromium', '零日漏洞']
search_keywords: ['Gemini Titanium', '谷歌安全模型', '漏洞自动修复', 'Chromium漏洞', '零日漏洞', 'Fairwind Beacon', '网络安全AI', '自动补丁', '漏洞验证模型', '中安科涨停']
image: '/images/google-security-model-restricted-access/aebd16286fc9f5ff.webp'
---

![封面](/images/google-security-model-restricted-access/aebd16286fc9f5ff.webp)

*谷歌新安全模型挖出140个漏洞，却只给审核伙伴用*

12月17日，谷歌发布安全模型 Gemini Titanium，能自主找洞、验证并写补丁。但它不向公众开放，只经 Fairwind Beacon 交付审核过的伙伴。多数团队短期内用不上，却可能要跟进更快的上游补丁。

## 自主找洞之后，它还包办了验证与补丁 {#section-1}

<figure><img loading="lazy" src="/images/google-security-model-restricted-access/2fbb2ac1cac67130.webp" alt="自主找洞之后，它还包办了验证与补丁"><figcaption>图注：自主找洞之后，它还包办了验证与补丁</figcaption></figure>

传统安全扫描工具大多停留在“报疑点”这一步。工具跑完代码，屏幕上会弹出一长串告警，但哪些能被攻击者利用、哪些只是无害的写法，依然要靠安全工程师逐条翻看代码去确认。

Gemini Titanium 把这个链条往后拉长了两步。按照官方发布的信息，它不仅能自主发现漏洞，还能自己验证漏洞是否可以被利用，并直接写出修复补丁。

在日常研发里，验证“可否利用”往往比发现可疑代码更耗时间。一旦模型能自主完成利用验证，交给工程师的就不再是未经筛选的告警清单，而是已经确认风险的问题。

不过，写得出补丁并不等于可以直接无人值守合入主干。目前的公开摘要未披露这些补丁的自动化通过率与误报情况，实际接入工程流程时，人工复核与回归测试依然省不掉。

## 三组测试数据，要分开看口径 {#section-2}

<figure><img loading="lazy" src="/images/google-security-model-restricted-access/a10364561563cce3.webp" alt="三组测试数据，要分开看口径"><figcaption>图注：三组测试数据，要分开看口径</figcaption></figure>

官方为这款模型列出了三组表现数据，把它们拆开来看，能更清楚地分辨厂商标称口径与日常使用条件之间的距离。

第一组数据来自开源浏览器项目。官方称在 Chromium 代码库中发现了 **140个** 未知漏洞，并且已验证的漏洞数量达到同级别竞品的 **5倍**。

这里的对比基准有明确范围。测试对象是 Chromium 这个特定的大型代码库，而 5 倍的差距是官方给出的横向口径，摘要中没有公开具体对比了哪几款竞品，也没有说明双方各自消耗的算力和测试时长。

第二组是一次授权测试的结果。模型在授权测试中仅用 **15分钟** 就发现了一个严重云漏洞。

单次测试跑出的速度，能证明它在特定授权环境下具备快速定位高危问题的能力，但一次观察不能推导出稳定频率。换一套权限结构更复杂或者日志不完整的云环境，耗时很可能会拉开差距。

第三组数据来自早期研究阶段。早期 5 名研究人员在 48 小时内报告了 **逾百个** 零日漏洞。

按基本算式估算，5 人工作 48 小时合计 240 人时，产出超过 100 个漏洞报告，折合每 2.4 人时推进超过 1 个零日漏洞的报告。这个效率明显高于纯手工审计的常规节奏，但摘要提到的是 5 名研究人员参与报告，并没有剥离人工在搭建测试环境与核对结果上投入的工作量，因此不能直接等同于纯无人运转的速率。

## 隔在门外的普通人与下游的补丁压力 {#section-3}

<figure><img loading="lazy" src="/images/google-security-model-restricted-access/d7853885a80d5baa.webp" alt="隔在门外的普通人与下游的补丁压力"><figcaption>图注：隔在门外的普通人与下游的补丁压力</figcaption></figure>

比技术指标更影响实际使用的，是它的分发方式。Gemini Titanium 不向公众开放，只通过 Fairwind Beacon 层级交付给经过审核的伙伴。

对于具备自主验证利用能力的漏洞挖掘工具，限制开放范围在安全行业并不意外。把这类能力直接放到公开接口上，防守方可以用它修补隐患，攻击方同样可以拿它批量寻找未修复的窗口。

这道门槛直接把使用者分成了两层。通过 Fairwind Beacon 审核的机构，有机会把前沿模型接入代码审计与云安全测试流程；普通开发者与中小安全团队则继续留在原有工具链里，短期内只能依靠现有扫描器或人工排查。

但这不意味着门外的人完全不受影响。Chromium 是众多桌面应用与嵌入式浏览器的底层内核，当谷歌用更高效率清理上游代码库时，开源组件的安全补丁发布节奏可能随之加快。对下游使用 Chromium 内核的研发团队来说，接下来更实际的功课是盯紧上游安全公告，缩短自家产品的跟进升级周期。

## 7只概念股涨停，离工具落地还有距离 {#section-4}

<figure><img loading="lazy" src="/images/google-security-model-restricted-access/bb83a43f7d7cb47a.webp" alt="7只概念股涨停，离工具落地还有距离"><figcaption>图注：7只概念股涨停，离工具落地还有距离</figcaption></figure>

消息传出的当天，A 股网络安全概念板块出现明显异动，共有 **7只** 个股涨停，中安科、海能达等封板。

二级市场习惯在消息公布的第一时间对新技术方向做出反应，但资本市场的涨停和实际业务落地之间还隔着几道关卡。

从现有公开信息看，Gemini Titanium 目前只面向审核过的伙伴交付，外部既看不到具体的合作名单，也不清楚它是否包含商业授权报价或本地化部署方案。国内安全厂商能否拿到接入资格、又能否把类似能力转化为自身产品的交付效率，目前都没有公开依据可以支撑判断。

## 深圳砖工点评 {#section-5}

<figure><img loading="lazy" src="/images/google-security-model-restricted-access/5c0ac291de5f9eba.webp" alt="深圳砖工点评"><figcaption>图注：深圳砖工点评</figcaption></figure>

Gemini Titanium 把漏洞发现、利用验证和补丁编写串成一条流水线，改变的是攻防双方比拼补丁响应的时间窗口。在模型仅经 Fairwind Beacon 向审核伙伴交付的现阶段，普通开发者和多数企业安全团队无法直接接入这一能力，但依赖 Chromium 等上游开源组件的业务方，需要提前做好更频繁打补丁的运维准备。后续可以重点核实两个公开信号：一是官方或合作方是否披露补丁合入率与误报数据，二是 Chromium 安全公告的更新频次是否出现明显上升。

---

### 关于作者 {#section-6}

**深圳砖工（Brick Worker）**
持续折腾 AI、数据库、硬件评测与技术可视化，用工程视角拆解行业动态。

*   **微信公众号**：深圳砖工
*   **B 站**：[深圳砖工的 B 站空间](https://space.bilibili.com/1064646720)
*   **知乎**：[深圳砖工](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**：[linhong-cn](https://github.com/linhong-cn)
*   **个人主页**：[linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/google-security-model-restricted-access/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
