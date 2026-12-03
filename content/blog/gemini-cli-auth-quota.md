---
title: Gemini CLI 认证方式与用量来源：API Key、Vertex AI 与 AI Pro 会员怎么选
linkTitle: Gemini CLI 认证与用量
date: 2026-12-03
lastmod: 2026-12-03
description: >-
  用 Gemini CLI 时最容易踩的坑是认证方式决定用量来源：API Key 走 AI Studio 配额，
  Vertex AI 走 GCP 计费，而个人 Google AI Pro 账号自 2026 年 6 月 18 日起对 CLI 的
  支持已调整。本文记录 /model 只列出 7 个模型的原因、用 curl 查看全量模型列表的方法，
  以及在 aistudio 查看 API 用量的入口。
author: Brick Worker Shenzhen
categories: [AI 观察]
tags: [Gemini CLI, Google AI Pro, API Key, Vertex AI, 用量配额]
search_keywords: [Gemini CLI, 认证方式, GEMINI_API_KEY, Vertex AI, Google AI Pro, 模型列表, aistudio 用量]
---

用 Gemini CLI 一段时间后，最让人迷惑的两件事是：**登录后 `/model` 怎么只能看到 7 个模型**、**用量到底算在谁的头上**。折腾明白后发现，答案其实都写在认证方式里——**你用哪种方式认证，就决定了用量从哪个池子扣**。

## 认证方式决定用量来源

三种认证方式，对应三条完全不同的计费/配额路径：

- **Gemini API Key（`GEMINI_API_KEY`）**：消耗的是 Google AI Studio / Gemini API 的配额。如果对应的 Google Cloud 项目没有绑定结算账号，走的是 API 免费层级（Free Tier）；绑定了结算账号，则按 Token 实际计费。**这不会占用网页端/App 端 Google AI Pro 订阅的用量**。
- **Vertex AI（Google Cloud 凭证 / API Key）**：消耗的是 Google Cloud Vertex AI 项目的配额与按量计费额度，与个人 Google AI Pro 会员无关。
- **Google 账号登录（OAuth）**：早期及部分文档曾把个人账号、Google AI Pro / Ultra 与 CLI 配额关联，但自 **2026 年 6 月 18 日**起 Google 调整了 Gemini CLI 与 Code Assist 的服务机制，个人免费、Google AI Pro 和 AI Ultra 账号直接登录对 Gemini CLI 的支持已调整/停止，CLI 侧更依赖付费 Gemini API 或企业/开发者授权路径。**因此不能把 Google AI Pro 会员当作 CLI 的主力稳定用量来源。**

一句话总结：**API Key 和 Vertex AI 的用量与 AI Pro 会员完全独立；OAuth 直连个人账号这条路已经不能指望了。**

## 现象：API Key 下 `/model` 只显示 7 个模型

用 API Key 登录后执行 `/model`，列表里只有 7 个模型——并不是账号权限问题，而是 CLI 的模型选择器展示的是一个精简列表：

![Gemini CLI /model 只显示 7 个模型](/images/gemini-cli/models.png)

## 查看全量模型列表并直接指定

想看到 API Key 可用的全部模型，用 REST 接口直接查：

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY" | grep '"name":'
```

查到的完整列表远比 `/model` 丰富，例如可以直接指定运行：

```bash
gemini --model gemini-4-hydrogen
```

![Gemini API 全量模型列表（curl 查询结果）](/images/gemini-cli/models_list.png)

## 在 aistudio 查看 API 用量

走 API Key 时，用量（Token 消耗）可以在 **https://aistudio.google.com/usage** 查看，按项目和模型维度统计，与网页端订阅用量相互独立。

## 结论

API Key 免费额度确实能"薅"一点 Token，但配额有限、且高峰期响应偏慢。从稳定性考虑，网页端/App 端正常使用 **Google AI Pro 会员**更省心；CLI 场景则建议把 API Key / Vertex AI 当作明确的按量成本来管理，而不是指望会员账号兜底。