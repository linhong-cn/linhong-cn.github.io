---
title: Hugo 站点里图片的正确放法：static/ 而不是 public/
linkTitle: 图片放 static
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  踩了个坑：图片放进了 public/，构建时被清掉。记一下 Hugo 里 static/、content/、assets/
  三个目录分别该放什么，以及网页引用图片的正确路径写法。
author: 深圳砖工
categories: [折腾记录]
tags: [OINK, Hugo, static, 图片, 笔记]
search_keywords: [Hugo, static, public, 图片路径, OINK, Hugo 静态资源]
type: docs
---

给博客加配图时，随手把图片放进了 `public/images/token_image/`，结果构建后线上 404。原因记在这里，避免再踩。

## public/ 不能放任何东西

`public/` 是 Hugo 的**构建输出目录**：`hugo` 每次运行都会重建它（`-d public`），这里面的文件：

- 不会被 Git 跟踪（`.gitignore` 已忽略）
- 不会被 GitHub Pages 部署带上（部署来自 Actions 重新构建的结果）
- 本地 `hugo` 一跑就没了

往里放图片 = 永远不会上线。

## 图片该放哪

| 目录 | 用途 | 线上路径 |
| --- | --- | --- |
| `static/` | 原样复制到站点根路径的静态文件（普通图片、字体、下载文件） | `/` + 相对路径 |
| `assets/` | 交给 Hugo 处理的资源（CSS、JS、经过 pipe 的图片） | 需按 relref/ref 生成 |
| `content/` | 文章正文；图片可放文章旁的子目录 | 需写相对路径 |

本站约定：博客配图统一放 `static/images/`，文章开头用绝对路径引用：

```markdown
![说明文字](/images/token_image/Xing4.1-Preview.png)
```

这样中英文两版文章共用同一张图，路径不会在语言切换时错位。

## 排查清单

图片 404 时依次检查：

1. 文件在 `static/` 下，而不是 `public/`
2. 引用路径是 `/images/...`（站点根路径），不是 `static/images/...`
3. 文件名拼写一致，`.png` 不是 `.jpg/.jpeg`，注意大小写
4. 本地先跑一次 `hugo server`，确认浏览器里能打开，再提交推送

> [!NOTE]
> 站点主题是 OINK（Hugo Module），主题目录不在仓库内，不要把图片放进 `themes/` 目录。