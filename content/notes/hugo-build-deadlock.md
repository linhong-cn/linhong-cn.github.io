---
title: Hugo 构建卡死的两个来源：断网与孤儿进程
linkTitle: Hugo 构建卡死
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  hugo server 卡在 Start building sites … 一动不动、页面打不开：先查
  proxy.golang.org 是否可达，再查有没有卡死的孤儿 hugo 进程占着模块缓存。
author: 深圳砖工
categories: [折腾记录]
tags: [OINK, Hugo, 排查, 笔记]
search_keywords: [Hugo, 卡死, proxy.golang.org, GOPROXY, hugo server, 孤儿进程]
type: docs
---

`hugo server` 启动后日志停在 `Start building sites …`，页面打不开、curl 也超时——记一下排查过程，避免再折腾半小时。

## 症状与两个根因

| 现象 | 根因 |
| --- | --- |
| 停 VPN 后构建挂起 | Hugo 每次构建要校验 Go 模块（go.sum），依赖 `proxy.golang.org` / `sum.golang.org`；这些域名不通就永久等待。`github.com` 通 != Go 代理通 |
| 开回 VPN/网络恢复后仍卡死 | 之前被超时杀掉的构建留下**孤儿 hugo 进程**（`ps` 里 0% CPU 状态 T/Ss 的），它们持有模块缓存锁，后续所有构建都死锁 |

排查顺序：

```bash
# 1. 网络：Go 模块代理可达吗（对比 github.com）
curl -s -m 5 -o /dev/null -w '%{http_code}\n' https://proxy.golang.org   # 000 = 不通
curl -s -m 5 -o /dev/null -w '%{http_code}\n' https://github.com       # 200 = 直连正常

# 2. 孤儿进程：一次只该有一个 hugo
ps aux | grep '[h]ugo'
```

## 修复

```bash
# 全清（包括卡死的），一次只跑一个 hugo
pkill -9 hugo

# 离线构建（模块已缓存，不需要 Go 代理）
GOPROXY=off GOSUMDB=off hugo server -D
```

环境干净后，离线构建整个站点只要 **0.4 秒**；之前卡死 30 分钟纯粹是环境脏 + 网络断的叠加效果。

## 预防

- 本地预览直接用离线标记启动，VPN 开关都不受影响：`GOPROXY=off GOSUMDB=off hugo server -D`
- 杀构建后确认没有残留：`ps aux | grep '[h]ugo'` 只有一个自己启动的服务
- `--renderToMemory` 只在内存渲染，不写 `public/`，更快也更干净
- 卡住别反复重试——每次失败都会留下新的孤儿进程，越清越死