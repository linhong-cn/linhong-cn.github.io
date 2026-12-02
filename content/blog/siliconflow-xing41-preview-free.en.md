---
title: "SiliconFlow opens up the Xing4.1-Preview API for free: 285B model, 1M context"
linkTitle: Free Xing4.1-Preview API
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  SiliconFlow has marked CTyun AI's Xing4.1-Preview as a free model: input, output, and
  cache hits all cost nothing. Complete real-name verification, create an API key, and
  use a 1M-token context for long documents, code, and multi-step agent work.
author: Brick Worker Shenzhen
categories: [AI deals]
tags: [SiliconFlow, Xing4.1-Preview, free API, agents]
search_keywords: [SiliconFlow, free model, Xing4.1-Preview, API key, 1M context]
---

SiliconFlow has marked the Xing4.1-Preview model as free — input, output, and cache hits are all free. In practice, response speed is not the fastest, so it suits occasional calls or long-document tasks; for speed-sensitive work, pair it with another model.

![Xing4.1-Preview](/images/token_image/Xing4.1-Preview.png)

## What you get

The model is CTyun AI's Xing4.1-Preview, with model ID `XingChenAGI/Xing4.1-Preview`.

| Item | Value |
| --- | --- |
| Total parameters | 285B |
| Active parameters | 17B |
| Context length | 1,048,576 tokens |
| Max output per request | 131,072 tokens |

That scale suits long documents, code, and multi-step agent tasks. Self-hosting a 285B model would take about eight 80GB GPUs just for the weights; through SiliconFlow's API you need no hardware at all, and every call costs 0.

## How to get it

1. Register and log in at the [SiliconFlow console](https://siliconflow.cn).
2. Go to "User Center → Real-Name Verification", choose personal verification, fill in your details, and complete facial recognition via an Alipay QR code on your phone.
3. Open the [Xing4.1-Preview model page](https://siliconflow.cn/models/XingChenAGI%2FXing4.1-Preview) and confirm that input, output, and cache hits are all marked free.
4. Create an API key on the "API Keys" page.

## Setup and usage

For calls, set the base URL to `https://api.siliconflow.cn/v1` and the model name to `XingChenAGI/Xing4.1-Preview`.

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
> Free models are rate-limited; check the model marketplace or detail page for exact numbers. The pricing page does not state an end date for the free tier.