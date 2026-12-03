---
title: "Gemini CLI auth: API key, Vertex AI, or Google AI Pro — which quota does each one consume"
linkTitle: Gemini CLI auth and quota
date: 2026-12-03
lastmod: 2026-12-03
description: >-
  Two confusing things about Gemini CLI: /model only lists 7 models after logging in,
  and it is never clear whose quota is being consumed. The answer is in the auth
  method. This post explains how API keys, Vertex AI and Google AI Pro differ in
  quota source, why the model selector is trimmed, and how to see the full model
  list and your usage.
author: Brick Worker Shenzhen
categories: [AI Watch]
tags: [Gemini CLI, Google AI Pro, GEMINI_API_KEY, Vertex AI, quota, models]
search_keywords: [Gemini CLI, auth, API key, GEMINI_API_KEY, Vertex AI, Google AI Pro, model list, AI Studio usage, quota]
---

After using Gemini CLI for a while, two things get confusing: **why `/model` only shows 7 models after you log in**, and **whose quota is actually being consumed**. The answer is written into the auth method — **how you authenticate decides which pool your usage is drawn from**.

## Auth method decides the quota source

Three auth methods, three completely different billing/quota paths:

- **Gemini API Key (`GEMINI_API_KEY`)**: consumes Google AI Studio / Gemini API quota. If there's no billing account on the Google Cloud project, you get the API Free Tier; with billing attached, you pay per token. **This does not touch the web/app-side Google AI Pro subscription quota.**
- **Vertex AI (GCP credentials / API Key)**: consumes the Google Cloud Vertex AI project's quota and pay-as-you-go billing — nothing to do with your personal Google AI Pro membership.
- **Google account login (OAuth)**: earlier docs linked personal accounts, Google AI Pro / Ultra, and CLI quota, but since **June 18, 2026**, Google has adjusted how Gemini CLI and Code Assist work — personal free, AI Pro and AI Ultra sign-in support has been adjusted/stopped, and the CLI leans on the paid Gemini API or enterprise/developer authorization. **So don't count on Google AI Pro as the main stable quota source for the CLI.**

In short: **API key and Vertex AI usage are fully independent of AI Pro; the OAuth route with a personal account is no longer something to rely on.**

## Symptom: /model lists only 7 models

After signing in with an API key, `/model` shows only 7 models — not a permissions problem, just a trimmed selector list:

![Gemini CLI /model 只列出 7 个模型](/images/gemini-cli/models.png)

## See the full model list and run a specific model

Query the REST endpoint directly for every model available to your API key:

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY" | grep '"name":'
```

The list is far richer than what /model shows, and you can run a specific model directly:

```bash
gemini --model gemini-4-hydrogen
```

![Gemini API 全量模型列表（curl 查询结果）](/images/gemini-cli/models_list.png)

## Check API usage in AI Studio

Token consumption is visible at **https://aistudio.google.com/usage**, broken down by project and model, independent of subscription usage on the web side.

## Conclusion

The free tier does let you grab some tokens, but quota is limited and responses can be slow at peak times. For stability, just use your **Google AI Pro** membership on the web/app side; for CLI work, treat the API key / Vertex AI as an explicit pay-as-you-go cost rather than expecting the membership to back you up.