---
title: 'AI通宵写完代码，Jira创始人醒来却全部扔掉'
linkTitle: 'AI通宵写完代码，Jira创'
date: 2027-01-01
lastmod: 2027-01-01
description: >-
  睡前把需求丢给 AI 通宵跑代码，醒来却先收到 CTO 追问昨晚烧掉数千美元，还得把整堆废代码全扔掉。 代码生成工具跑得越来越快，研发团队的整体进度条却经常纹丝不动。 Atlassian 在 11 月发布的 AI SDL
author: '深圳砖工'
categories: ['折腾记录']
tags: ['AI coding', 'Jira', 'software development', 'AI agents', 'developer productivity', 'AI编程']
search_keywords: ['AI通宵写完代码，Jira创始人醒来却全部扔掉', 'AI Wrote Code Overnight, Jira Founder Woke Up and Threw It All Away']
image: '/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/7eee475bf0f3c426.webp'
---

![封面](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/7eee475bf0f3c426.webp)

![深圳砖工动态签名](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/d82952e322d3af3b.gif)

# AI通宵写完代码，Jira创始人醒来却全部扔掉

睡前把需求丢给 AI 通宵跑代码，醒来却先收到 CTO 追问昨晚烧掉数千美元，还得把整堆废代码全扔掉。

## AI 写了近七成代码，团队交付却卡在门口 {#section-1}

![图注：69.7%代码由AI起草，CI流水线却成拥堵点](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/49d3ea577096345b.webp)

代码生成工具跑得越来越快，研发团队的整体进度条却经常纹丝不动。

Atlassian 在 11 月发布的 AI SDLC Index（软件开发生命周期指数）显示，在 227 家企业样本中，**AI 编写代码占合并代码的比例已达 69.7%**。近七成代码交由 AI 起草，单兵出活的速度肉眼可见地飙升。

可到了自家门里，这套顺风局却换了副模样。Atlassian 内部有近 1 万名研发人员，代码合并请求数量一激增，提交后自动跑测试和打包的 CI 流水线反而成了拥堵点。

过去是写代码慢、流水线空转等人。如今代码像开闸放水一样涌过来，测试和打包的管道口还是那么窄，所有人只能堵在门口排队。

Mike Cannon-Brookes 在 Latent Space 访谈中直言，去问任何一家 1 万名工程师公司的 CTO，对方大概率都会发愁：每个人都说变快了，整体交付效率却没同步抬升。

至于 AI 会不会让原本效率高出十倍的程序员变成百倍程序员，Mike 用“巫师塔”打了个比方。顶尖开发者摸索出的高回报做法，短期内确实能拉开差距，但很快会被同行复制和简化，**长期来看这种效率差距未必会一直存在**。

## 无人软件工厂的神话，为何一觉醒来全盘搞砸 {#section-2}

![图注：单轮99%准确率，连跑1000轮后误差滚雪球](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/ef4d792d13501d2d.webp)

眼看 AI 已经能自己写代码、修 Bug、跑测试并提交合并请求，硅谷开始热捧“无人软件工厂”（Dark Factory）概念。不少人甚至畅想，以后可以彻底淘汰人类代码审查。

Jira 联合创始人兼 Atlassian CEO Mike Cannon-Brookes 亲自下场重度使用后，直接泼了盆冷水。他多次在睡前把任务交给能自主调工具的 Agent 通宵执行，醒来就收到 CTO 发消息追问：“你昨晚到底干了什么？”

短短一夜烧掉数千美元，还不算最夸张的。Mike 提到，整个行业里甚至有人烧掉**十万美元** Token 后，才惊觉产出的结果彻底搞砸。

钱烧了、活没成，核心病根出在误差滚雪球。Mike 复盘时点出两个致命操作：要么没做足够的小规模测试，直接把任务规模扩大一千倍；要么单轮准确率看似有 90% 甚至 99%，连续跑上一千轮后，微小误差不断累积，最后只剩一堆全得扔掉的废代码。

面对这种失控，他提出了相反的思路：**Living Factory（有生命的软件工厂）**。指望无人软件工厂神奇地造出所有产品是个糟糕的想法，人类必须投入同等甚至更多的精力，持续维护和改造工厂本身。

至于还要不要人类审查，他的判断很克制：不是所有代码都需要审查，但这不意味着所有代码都不需要。真正的难题，是分辨哪些变更能直接放行、哪些必须由人盯紧。

## 企业开始算投资回报，不再闭眼烧 Token {#section-3}

![图注：接入2500亿节点图谱](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/bbca0bcd268b515f.webp)

狂热烧钱的阶段过去后，企业采购端已经开始踩刹车算账。

Atlassian 的 AI SDLC Index 汇集了 500 多家工程组织、超过 34 万名工程师的数据。Mike 透露，数据显示 **AI 相关支出正在下降**，企业开始认真核算投入产出比。

除了花出去的钱，工程团队如今更盯着一个新指标：Code Survivorship（代码留存率）。过去大家拿到 AI 生成的代码往往直接合入发布，现在则谨慎得多，会反复核查哪些代码真正留了下来、没在几天后被推倒重来。不过他也明确补充，单月数据还不足以构成长期趋势。

为了让 Agent 干活别太费钱，Atlassian 搬出了压箱底的工程积累。他们花了八年构建 Teamwork Graph（把项目、文档和人员关系连成一张企业协作底网），如今对象和连接已超过 **2500 亿个**。

在一些实际案例中，接入这套图谱后，完成相同任务的 Token 消耗降低了 20%、30%，甚至超过 40%。团队还会把 Agent 会话沉淀成记忆反馈给下一次查询，而且实测用命令行工具比接 MCP（模型上下文协议）更能省 Token。

在人机协作方式上，他们也不再迷信全自动黑盒。今年 10 月，Atlassian 推出 AMP（智能体多人协作协议），把人类与 Agent 拆成结对共写、委派参会、来回追问和循环自主执行 4 种模式，让协作回到 Jira、Trello 等日常产品界面，而不是把人全锁在终端前。

## 砖厂堆满了砖，盖不起房子的维护费谁来扛 {#section-4}

![图注：代码留存率不测就撤人，省工时赔稳定性](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/4b01910cfaabaf55.webp)

代码生成越来越便宜之后，软件工程真正难的部分反而露出了水面。

首先是造出来却没人用。Mike 直接拿砖厂打比方：生产了越来越多的砖，却没有真正建成房子，新功能源源不断写出来，最后只躺在货架上无人问津。

为此 Atlassian 在内部做了 Story Factory。它能读取原生客户端代码并像素级复刻界面，支持切换语言、主题和深色模式，**一次性生成 20 段完整 4K 演示视频**，帮产品先把故事讲清楚。

其次是还没完全显形的后台维护成本。为了缓解 CI 流水线拥堵，Atlassian 正在尝试减少每次合并时运行的测试数量，再定期执行全量测试。但 Mike 直言，随着代码和组件膨胀，依赖更新与开发环境维护的成本也可能继续上升，访谈里目前尚未给出具体量化数字。

落到中小团队和一线开发者眼下，有三项现实取舍比追捧无人接管更迫切：

- 先拉通代码留存率与 CI 排队时长，别只盯着个人出码速度，看清合进去的代码到底活了多少、卡在哪一环。
- 跑长循环 Agent 前先做小步验证并卡死预算上限，单步 99% 的准确率扛不住一千轮无监督连跑。
- 团队工具升级要留出过渡台阶。Mike 用“骑马不能一下子坐进宇宙飞船”形容全球 3 万名员工的转型，从提示词、小段脚本到循环工厂，得按真实消化节奏一步步来。

## 深圳砖工点评 {#section-5}

![图注：代码半夜自动生成](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/b7eeef8029931d35.webp)

把写代码的闸门拧开，**测试的漏斗却还只有针眼大**。卖无人软件工厂的只算单兵出码速度，不提 CI 堵车和千轮误差雪崩。背后更藏着 2500 亿个节点撑起的图谱底座，写得越快，**废码返工的销毁成本越高**。

没有八年图谱积累的中小团队，**Token 账单和环境维护费**会直接卡在后台，单月支出回落还不足以证明行业跑通了稳态。连代码留存率都不测就急着撤人，省下敲键盘工时，赔掉整条线稳定性。

代码可以半夜自动生成，**线上事故可不会自动背锅**。

> 参考来源：[InfoQ 中文](https://www.infoq.cn/article/dvlBk8Ef92u5bF5A4eAR)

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

<img src="/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
