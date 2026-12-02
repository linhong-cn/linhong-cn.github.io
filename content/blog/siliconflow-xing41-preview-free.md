---
title: 硅基流动免费开放星辰 Xing4.1-Preview：285B 模型、1M 上下文
linkTitle: Xing4.1-Preview 免费 API
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  硅基流动已把天翼 AI 星辰 Xing4.1-Preview 标为免费模型，输入、输出与缓存命中都不收费。
  完成实名认证后创建 API Key，即可用 1M 上下文处理长文档、代码与智能体任务。
author: 深圳砖工
categories: [AI 优惠]
tags: [硅基流动, Xing4.1-Preview, 免费 API, 智能体]
search_keywords: [硅基流动, SiliconFlow, Xing4.1-Preview, 免费模型, API, 1M 上下文, 智能体]
---

硅基流动已把星辰 Xing4.1-Preview 标为免费模型——输入、输出与缓存命中都不收费。实测响应速度不算很快，适合偶尔调用或跑长文本任务；追求速度的场景建议搭配其他模型。

![Xing4.1-Preview](/images/token_image/Xing4.1-Preview.png)

## 能领什么

可调用的是天翼 AI 星辰 Xing4.1-Preview，模型 ID 为 `XingChenAGI/Xing4.1-Preview`。

| 项目 | 数值 |
| --- | --- |
| 总参数 | 285B |
| 激活参数 | 17B |
| 上下文长度 | 1,048,576 Tokens |
| 单次最大输出 | 131,072 Tokens |

这个量级适合长文档、代码与多步骤智能体任务。自己部署这款 285B 模型光权重就需要约 8 张 80GB 显卡；走硅基流动 API 不用准备机器，调用费用为 0。

## 怎么领

1. 打开 [硅基流动控制台](https://siliconflow.cn) 注册并登录。
2. 进入「用户中心 → 实名认证」，选择「个人实名认证」，填写个人信息后用手机支付宝扫码完成人脸识别。
3. 打开 [Xing4.1-Preview 模型页](https://siliconflow.cn/models/XingChenAGI%2FXing4.1-Preview)，确认输入、输出与缓存命中均标为免费。
4. 在「API 密钥」页创建 API Key。

## 开通与使用

调用时 Base URL 填 `https://api.siliconflow.cn/v1`，模型名填 `XingChenAGI/Xing4.1-Preview`。

```bash
curl https://api.siliconflow.cn/v1/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "XingChenAGI/Xing4.1-Preview",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

> [!NOTE]
> 免费模型有限速，具体数值以模型广场或详情页为准。价格页未标注免费截止日期。