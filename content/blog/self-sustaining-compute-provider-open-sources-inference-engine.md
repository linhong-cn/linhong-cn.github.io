---
title: '自己还在赚钱的算力商，元旦把推理引擎全开源了'
linkTitle: '自己还在赚钱的算力商，元旦把'
date: 2027-01-02
lastmod: 2027-01-02
description: >-
  机房里的PCIe显卡按秒烧着租金，可并发一高首字就卡成幻灯片，偏偏一家持续盈利的AI基建商把帮自己抠利润的推理引擎全开源了。 自2024年起持续盈利的是石科技宣布，以Apache 2.0协议开源线上生产级推理引擎Meta
author: '深圳砖工'
categories: ['折腾记录']
tags: ['inference-engine', 'open-source', 'AI-compute', 'LLM-inference', 'China-AI', 'AI算力']
search_keywords: ['自己还在赚钱的算力商，元旦把推理引擎全开源了', 'Profitable Compute Provider Open-Sources Its Inference Engine on New Year''s Day']
image: '/images/self-sustaining-compute-provider-open-sources-inference-engine/8c2fd2248efb9190.webp'
---

![封面](/images/self-sustaining-compute-provider-open-sources-inference-engine/8c2fd2248efb9190.webp)

![深圳砖工动态签名](/images/self-sustaining-compute-provider-open-sources-inference-engine/688a1cb7018de9b4.gif)

# 自己还在赚钱的算力商，元旦把推理引擎全开源了

机房里的PCIe显卡按秒烧着租金，可并发一高首字就卡成幻灯片，偏偏一家持续盈利的AI基建商把帮自己抠利润的推理引擎全开源了。

自2024年起持续盈利的是石科技宣布，以Apache 2.0协议开源线上生产级推理引擎Meta-Infer，并同步公开559处生产级补丁。这家纳管算力已超**20000P**、手握十余座智算中心和2座国家级超算中心的服务商，几个月前曾因纯软件拉升DeepSeek输入吞吐近7倍引发关注。把帮自己省钱的底盘代码直接交出来，外人看着费解，算清背后的算力生意才看得懂。

## 16张旧卡月省10.25万，先算清哪笔没扣？ {#section-1}

![图注：16卡月结余10.25万，电费尚未扣除](/images/self-sustaining-compute-provider-open-sources-inference-engine/ea673852bc738720.webp)

跑推理的算力商最怕一件事：**服务器租金按秒刚性扣除**，Token却只能按需一个一个往外卖。显卡不管是在满载跑模型，还是卡在卡间通信上干等，每一秒的折旧都在烧钱。

是石科技这次披露了一套纯PCIe集群的经营测算。以跑Step-5的**16卡集群**为例，每月推理流水扣除服务器硬件租金后，整套集群能结余约10.25万元，平摊到每台服务器约为5.1万元。

![新闻实拍｜是石科技单台服务器月利润测算图表｜图源：量子位](/images/self-sustaining-compute-provider-open-sources-inference-engine/b2c72e0ff1373ba2.jpg)

这笔结余看着诱人，但离真正落袋的净利润还有距离。测算仅扣除了服务器租金，电费、机房运维杂费并未剔除，实际能赚多少还得看订单饱和度与客户折扣；商业测算中还按95%估算了缓存命中率。

省钱的核心抓手落在编程Agent这类长轮次场景上。工程师让Agent微调十几行代码，它得把整个工程文件、多轮历史对话和工具返回值全啃一遍；转头再修个小bug，前面那堆上下文还得重嚼。Meta-Infer把未变动的系统提示词与前序计算状态缓存复用，GPU才能从重复劳动里抽身去接新单。

## 带宽卡死40GB/s，如何把硬件逼回及格线？ {#section-2}

![图注：卡间带宽锁死40GB/s，量化砍掉七成流量](/images/self-sustaining-compute-provider-open-sources-inference-engine/3eb31e174601745e.webp)

没有NVLink高速互联的纯PCIe集群，多卡之间集合通信带宽被死死限在**39—40 GB/s**。模型做分布式切分后，卡间频繁交换梯度与激活值，流量一上来全堵在路上。

Meta-Infer的解法是通信前先压缩数据，把跨卡传输字节数直接砍掉50%至75%，再通过调度把通信耗时藏进计算周期里。在其余配置完全不变、单开通信量化的同机对照中，Step-5靠通信量化抠出的时延，刚好把首字响应中位数从危险区拉进4秒商用及格线。

![新闻实拍｜是石科技DeepSeek推理吞吐优化对比图表｜图源：量子位](/images/self-sustaining-compute-provider-open-sources-inference-engine/baaa5c167e770ff8.jpg)

另一头卡脖子的瓶颈是显存。动辄数十万Token的长程请求极易把KV缓存（存放历史上下文计算结果的临时内存区）撑爆。Meta-Infer高保真保留关键位置编码，深度压缩其余维度，并借助主机内存做分级卸载搬运。实测单Token显存开销降幅超**43%**，原本跑到256K长文本就溢出的方案，上限被拔高到512K乃至1M。

权重、显存缓存和卡间通信3处全上量化，效果会不会打折？团队拉来未量化的高精度底座做教师模型，用量化感知蒸馏在训练阶段对齐误差。4-bit版本整体稳住了表现，但在细分基准上仍有分化：抽象推理ARC-AGI-2有不小提分，高难度综合基准GPQA-Diamond则略有回落。

## 10倍吞吐差距，是比出来的还是凑出来的？ {#section-3}

![图注：6项SLA未全过，10倍吞吐是分母凑的](/images/self-sustaining-compute-provider-open-sources-inference-engine/a106ecaedeab4a71.webp)

把并发无脑拉满刷出漂亮吞吐不难，难的是商用客户验收时要卡死服务等级协议（SLA，即服务商对响应速度的硬性承诺）。是石科技这次把真实编程Agent流量灌进纯PCIe集群，让Meta-Infer与业内主流框架SGLang（v1.0.1）同台对齐切分策略，硬扛6项商用指标。

这6道坎里包括首字延迟中位数（P50）必须在**4秒内**、99%的请求（P99）在30秒内响应，以及字间延迟P99压在40毫秒以内。结果在Step-5测试中，原生SGLang在各档并发下都没能同时通关全部6项指标。

![新闻实拍｜Meta-Infer与SGLang在纯PCIe集群上｜图源：量子位](/images/self-sustaining-compute-provider-open-sources-inference-engine/343084adb8f9b909.jpg)

也正因如此，对比图里标注的**近10倍输出吞吐差距**，实际上是拿SGLang未达标状态下的数值作分母算出来的，不能直接等同于同等SLA下性能翻10倍。它的真实工程意义在于：原本连商用及格线都爬不上去的老旧PCIe机器，换上引擎后终于能接商用单了。

把并发锁死单看时延，还能看出另一层工程取舍。DeepSeek-V4.1-Flash在吞吐猛增、逐字生成变快的同时，P99首字延迟反而微微翘头。这意味着实时多轮问答和高吞吐长文本生成，在落地调参时很难两头兼得。

同步公开的**559处生产级补丁**，价值全在排雷。很多算子切到长尾卡上不报错也不崩溃，只因SRAM容量不足静默退回低效通用实现，定位并验证不引发崩溃往往要耗掉几周。Meta-Infer深度兼容SGLang，还支持仅用CPU通过 `--dry-run` 预演启动图，方便团队直接对照排查。

## 开源换服务单，中小团队接盘先核哪几项？ {#section-4}

![图注：开源换服务单，中小团队先核3项](/images/self-sustaining-compute-provider-open-sources-inference-engine/811fa9f679f1957d.webp)

把生产级代码全盘交给GitHub，并非做慈善，而是算准了技术迭代周期。模型架构一改、芯片制程一换，或者业务从单轮问答转向多轮Agent，单一版本的软件底座往往守不过一年半载。

是石科技手里握着从算力池搭建到运维的闭环，真实流量踩出的瓶颈能在大规模集群里快速复现修复，自家智算中心省下的电费和折旧也是直接利润。更重要的是，开源先把**闲置PCIe长尾卡拉回及格线**，后续的异构模型上线、集群扩容和7×24小时驻场维保，自然转化成高价值技术服务单。

这套“二八开”打法也在向国产芯片延伸。团队沉淀80%的跨硬件调度与资源分配模块，工程师只盯最底层的20%原生算子与通信。在天垓150S上仅定制约20%底层算子，切到950DT时则直接复用长文本并行与量化积累。在华为CANN Bench公开评测中，2名工程师用时25天跑出**7895.32分**，位列950PR榜第4名。当然，仅凭2款国产芯片案例还不能推导出所有硬件迁移都能省下80%工时。

对打算试水的中小算力团队而言，拉代码上线前至少有3项要自己核实：
- **先跑垂类回归**：4-bit量化下GPQA-Diamond基准已有回落，不能只看综合分，必须用自家业务题库实测精度。
- **重算全口径成本**：10.25万元的月度测算未扣电费与机房运维，按自家电价、上架率和真实订单折扣重算回本周期。
- **按场景拆调参**：实时问答盯紧P99首字延迟，长文本批处理再放开吞吐，别指望一套参数通吃所有流量。

## 深圳砖工点评 {#section-5}

![图注：代码能免费克隆](/images/self-sustaining-compute-provider-open-sources-inference-engine/0436be8114061c5a.webp)

白送核心推理代码，图的是让滞销旧卡重新接单。中小算力商压着一批PCIe长尾卡，自己养团队改算子根本划不来。免费代码先帮旧卡跨过及格线，**后续调优与驻场维保**才好收钱。

国产AI基建这轮靠工程韧性打出了真实性价比。2个人25天冲进CANN Bench前列，天垓150S与950DT的复用也把**非标硬件逼出了商用吞吐**。开源仓库只是静态起点。离开20000P集群的真实流量，外部团队还得自己啃下**20%的底层算子**。

代码能免费克隆，**异构算子的工程闭环**抄不走。

> 参考来源：[量子位](https://www.qbitai.com/2027/01/520603.html) · [澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34833599) · [腾讯新闻](https://news.qq.com/rain/a/20270102A0BYEX00)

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

<img src="/images/self-sustaining-compute-provider-open-sources-inference-engine/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
