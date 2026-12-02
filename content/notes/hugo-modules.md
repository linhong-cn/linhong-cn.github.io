---
title: Hugo 模块备忘
linkTitle: Hugo 模块
description: 固定版本、离线构建和常见告警的处理备忘。
weight: 10
icon: fa-solid fa-cube
search_keywords: [Hugo modules, go.mod, OINK, 模块]
---

## 固定版本 {#pin-version}

用 Hugo Modules 时，`go.mod` 里应该固定到确切的标签版本：

```bash
hugo mod get github.com/pgsty/oink@v1.8.0
```

> [!WARNING]
> 不要跟踪 `main`。发布标签加上 `go.sum` 才能保证本机与 CI 构建一致。

## 验证实际版本 {#verify-version}

```bash
hugo mod graph | grep github.com/pgsty/oink
```

如果本地用了 `HUGO_MODULE_REPLACEMENTS` 或 Go workspace，生产构建前要清掉它们。

## 生产构建 {#production-build}

```bash
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings
```

这篇是占位示例笔记，后续会补充我实际遇到的告警与处理方法。
