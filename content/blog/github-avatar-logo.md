---
title: 给站点换上 GitHub 头像
linkTitle: 换上 GitHub 头像
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  按 OINK 品牌外观文档，把 GitHub 头像下载到站点静态目录，
  只用一行配置让它成为顶栏与页脚的站点标识。
author: 深圳砖工
categories: [折腾记录]
tags: [OINK, Hugo, 品牌外观]
search_keywords: [GitHub 头像, OINK logo, params.logo, static images, 品牌外观]
---

> 了解 OINK 的 Logo 配置，把 GitHub 头像变成站点标识；下载图片、写一行配置，再验证构建与页面输出。

---

我们把这个站点的 Logo 换成了 GitHub 账号头像。做法是纯站点配置：图片放在 `static/` 下，配置写在 `hugo.yml` 的 `params.logo` 里，不需要改主题文件。

## 准备图片 {#prepare-image}

OINK 从站点的 `assets/` 或 `static/` 目录读取 Logo。这里用 `static/`：文件按原样发布，路径直观。

先从 GitHub API 拿到头像地址，再下载 256×256 的 PNG 到 `static/images/`：

```bash {title="终端"}
mkdir -p static/images
curl -fsSL 'https://avatars.githubusercontent.com/u/360903319?v=4&s=256' \
  -o static/images/avatar.png
file static/images/avatar.png
```

得到的文件应该是 `PNG image data, 256 x 256`。比 22px 的顶栏图标大不少，正好兼顾页脚和缩放屏。

> [!NOTE]
> 不涉及主题文件。OINK 是 Hugo 模块，直接改模块缓存或主题目录会在下次升级时被覆盖；站点自己的图片和配置才能跟着仓库一起走。

## 写配置 {#configure}

按[品牌外观文档](https://oink.pgsty.com/zh/docs/customize/brand/)，`params.logo` 是方形图标的路径，顶栏、侧栏顶部与页脚共用。在 `hugo.yml` 的 `params` 下加一行：

```yaml {title="hugo.yml"}
params:
  logo: images/avatar.png
  offline_search: true
  # 其余配置保持不变
```

这里的路径相对 `static/`（或 `assets/`），所以实际文件是 `static/images/avatar.png`。头像在两种深浅色下都能看清，不需要额外的深色版图片；如果换成对比度不足的图，再考虑用 SVG 内嵌样式适配系统配色。

1. 下载头像到 `static/images/avatar.png`。
2. 在 `hugo.yml` 中设置 `params.logo`。
3. 构建并在浏览器里确认顶栏与页脚的显示。
{.steps}

## 验证 {#verify}

按生产环境的方式构建，顺便确认没有意外告警：

```bash {title="终端"}
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings
```

然后在生成的 HTML 里确认 Logo 已经出现，并打开图片地址检查文件：

```bash {title="终端"}
grep -o -E '<img[^>]*(avatar|logo)[^>]*>' public/index.html | head -5
curl -s -o /dev/null -w 'avatar:%{http_code} type:%{content_type}\n' \
  http://localhost:1314/images/avatar.png
```

页面里应当能看到 `src=/images/avatar.png`、`class=td-nav-logo` 的 `<img>`；本地服务返回 `avatar:200 type:image/png` 就说明图片已经被正确发布。

## 小结 {#summary}

换头像只用了两样东西：一张放在 `static/images/` 的图片，一行 `params.logo` 配置。OINK 负责把它渲染到顶栏与页脚；以后想换头像，覆盖这张图片或改路径即可。

这篇记录也是一次小验证：站点改外观时，先读文档里的配置键，再动手；构建没有告警、页面里真的出现新图片，才算完成。
