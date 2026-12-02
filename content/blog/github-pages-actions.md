---
title: 用 GitHub Actions 把 OINK 站点发布到 GitHub Pages
linkTitle: Actions 部署
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  仓库里的 Hugo 源文件不会自动变成网站：把 Pages 的构建方式从 legacy 换成
  Actions 工作流，推一次 main 就上线。
author: 深圳砖工
categories: [折腾记录]
tags: [OINK, Hugo, GitHub Pages, CI]
search_keywords: [GitHub Actions, GitHub Pages, OINK 部署, build_type, legacy, workflow]
---

> 了解 GitHub Pages 两种构建方式的差别，用一份 Actions 工作流把 Hugo 源文件构建成站点并发布，再逐条核对线上输出。

---

这个仓库装的是 Hugo 源文件：`hugo.yml`、`go.mod`、`content/`、`data/`。但仓库里有源文件不等于有网站。第一次推送后线上一直是旧页面，`/en/`、`/blog/` 全是 404，原因就出在 Pages 的构建方式上。

## 问题：Pages 只在发布文件 {#problem}

仓库的 Pages 设置是 `build_type: legacy`，也就是「直接发布某个分支目录」。它把 `main` 根目录里的文件原样搬上 CDN，不会运行 `hugo`。所以：

- `content/*.md` 只是文本，没人把它渲染成 HTML；
- 首页仍然是之前手建的测试 `index.html`；
- 删掉那个文件后，首页直接没有内容。

站点真正的样子，只有跑过 `hugo` 之后才存在。Hugo Module 形式的主题还需要 Go 去拉取 `github.com/pgsty/oink`，legacy 模式两者都不提供。

## 做法：换成 Actions 构建 {#solution}

OINK 的[发布上线](https://oink.pgsty.com/zh/docs/admin/deploy/)文档给了一份现成的工作流：Go 装依赖、Hugo 构建、把 `public/` 作为 Pages artifact 上传，再由 `deploy-pages` 发布。不需要 `gh-pages` 分支。

把文件放到 `.github/workflows/github-pages.yaml`：

```yaml {title=".github/workflows/github-pages.yaml"}
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: github-pages
  cancel-in-progress: false

env:
  GOWORK: off
  HUGO_MODULE_WORKSPACE: off
  HUGO_CACHEDIR: ${{ github.workspace }}/.hugo_cache

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - uses: actions/setup-go@v7
        with:
          go-version: stable
          cache-dependency-path: go.sum
      - id: pages
        uses: actions/configure-pages@v6
      - uses: peaceiris/actions-hugo@v3
        with: { hugo-version: latest }
      - run: go mod download github.com/pgsty/oink
      - run: |
          hugo --cleanDestinationDir --gc --minify --environment production \
            --printPathWarnings \
            --baseURL "${{ steps.pages.outputs.base_url }}/"
      - uses: actions/upload-pages-artifact@v5
        with: { path: public }

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

几个容易漏掉的设置：

- **`GOWORK: off` 与 `HUGO_MODULE_WORKSPACE: off`**：CI 机器上如果恰好有同级的 Go workspace，构建会误用它，结果和线上不一致。
- **`setup-go` 必须在 Hugo 之前**：主题以 Hugo Module 安装，`hugo` 要靠 Go 拉取模块。
- **`--baseURL` 取自 `configure-pages`**：站点地址由 GitHub 算出来，不必手写。
- **`permissions` 三件套**：`pages: write` 与 `id-token: write` 是部署 API 的凭据。

1. 先把线上站点改回「有内容」的状态，确认构建命令本地可跑通。
2. 在仓库 Settings → Pages → Build and deployment 把 Source 设为 **GitHub Actions**。
3. 推送一次 `main`，到 Actions 标签页看第一次运行。
{.steps}

## 验证 {#verify}

构建要在本地先用同一套命令跑通，再交给 CI：

```bash {title="终端"}
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production \
  --printPathWarnings --baseURL "https://linhong-cn.github.io/"
```

构建以 `Total in …` 结束且没有告警，才算通过。部署完成后，用一组状态码确认线上真的换了：

```bash {title="终端"}
for p in / /en/ /blog/ /notes/ /about/ /llms.txt /index.md /images/avatar.png; do
  curl -s -o /dev/null -w "$p:%{http_code}\n" "https://linhong-cn.github.io$p"
done
```

全部返回 `200` 之后，再确认标题与资源确实来自新站点，而不是缓存里的旧首页：

```bash {title="终端"}
curl -s https://linhong-cn.github.io/    | grep -o '<title>[^<]*</title>'
curl -s https://linhong-cn.github.io/en/ | grep -o '<title>[^<]*</title>'
```

## 小结 {#summary}

源文件在仓库里，`public/` 不进 Git，由 CI 构建后发布。这样每次升级 OINK 只需要改 `go.mod` 的标签，每次写文章只需要 `git push`。

一个值得记住的判断：构建成功不等于发布成功。`legacy` 模式不会报错，它只是安静地发布了错的东西。
