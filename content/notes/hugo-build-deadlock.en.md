---
title: "Two causes of a hung Hugo build: dead network and orphan processes"
linkTitle: Hung Hugo build
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  hugo server frozen at "Start building sites …" with pages never loading:
  first check whether proxy.golang.org is reachable, then check for orphaned
  hugo processes holding the module cache lock.
author: Brick Worker Shenzhen
categories: [Projects]
tags: [OINK, Hugo, troubleshooting]
search_keywords: [Hugo, hang, proxy.golang.org, GOPROXY, hugo server, orphan process]
type: docs
---

`hugo server` stops after "Start building sites …" and pages never come up — curl times out too. Recording the diagnosis so it doesn't cost another half hour next time.

## Symptoms and two root causes

| Symptom | Root cause |
| --- | --- |
| Build hangs after VPN is off | Hugo verifies Go modules (go.sum) on every build via `proxy.golang.org` / `sum.golang.org`; unreachable means it waits forever. `github.com` being reachable does not guarantee the Go proxies are |
| Still hangs after network returns | Earlier builds that were killed by timeout leave **orphan hugo processes** (showing T/Ss state at 0% CPU). They hold the module cache lock, so every new build deadlocks |

Diagnostic order:

```bash
# 1. Network: is the Go proxy reachable (compare with github.com)
curl -s -m 5 -o /dev/null -w '%{http_code}\n' https://proxy.golang.org   # 000 = unreachable
curl -s -m 5 -o /dev/null -w '%{http_code}\n' https://github.com       # 200 = direct OK

# 2. Orphan processes: only one hugo should exist
ps aux | grep '[h]ugo'
```

## Fix

```bash
# Kill everything (including stuck ones); never run more than one hugo
pkill -9 hugo

# Offline build (modules already cached; Go proxy not needed)
GOPROXY=off GOSUMDB=off hugo server -D
```

With a clean environment, an offline build of the whole site takes **0.4 seconds**; the 30-minute hang was purely the combination of a dirty environment and a dead network.

## Prevention

- Start local preview with offline flags so toggling the VPN never matters: `GOPROXY=off GOSUMDB=off hugo server -D`
- After killing a build, confirm nothing lingers: `ps aux | grep '[h]ugo'` shows only your own server
- `--renderToMemory` renders in memory without writing `public/` — faster and cleaner
- Don't retry the same hung build repeatedly: each failure leaves another orphan, making things worse