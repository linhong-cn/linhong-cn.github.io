---
title: 本地启动与排查
linkTitle: 本地启动
description: 本站本地预览的启动方式、端口约定，以及 hugo server 卡住时怎么排查。
weight: 20
icon: fa-solid fa-terminal
search_keywords: [hugo server, 本地预览, 端口, hugo_build.lock, 排查]
---

## 启动 {#start}

在本仓库根目录：

```bash
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```

打开 <http://localhost:1314/>。默认是 Fast Render 模式，改内容只增量重建；要每次全量重建加 `--disableFastRender`。

日常三件事的入口：

| 想做什么 | 命令 |
| --- | --- |
| 本地预览 | `hugo server --bind 127.0.0.1 --port 1314 --appendPort=false` |
| 只构建不服务 | `hugo --destination /tmp/hugo-check` |
| 生产构建（与 CI 一致） | `hugo --cleanDestinationDir --gc --minify --environment production` |

> [!NOTE]
> 端口固定 **1314**，因为本机其它 Hugo 项目占着默认的 1313。`--appendPort=false` 让站内链接不带端口后缀，避免和线上路径不一致。

## 卡在 “Start building sites …” 不动 {#stuck}

现象：命令打印完 `Start building sites …` 和版本号后没有任何输出，不报错也不结束，`curl` 本地端口返回 000。

原因通常不是配置，而是**之前被挂起（`STAT` 为 `T`）的 hugo 进程**还拿着 `.hugo_build.lock` 或占着端口。新的 `hugo server` 在等这把锁。

排查与处理：

```bash
# 1. 找出状态为 T（已挂起）的进程
ps -o pid,stat,command -ax | grep "[h]ugo"

# 2. 强杀这些进程
kill -9 <PID> ...

# 3. 清掉残留锁文件
rm -f .hugo_build.lock

# 4. 重新启动
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```

确认端口是谁在监听：

```bash
lsof -nP -iTCP:1314 -sTCP:LISTEN
```

确认构建本身是否正常（不启服务，不会卡锁）：

```bash
hugo --destination /tmp/hugo-check --logLevel info
```

这一步能在 1 秒内跑完并输出页面统计，说明主题、配置、内容都没问题，问题只在锁或端口。

## 常见噪声 {#noise}

- **`CVDisplayLinkCreateWithCGDisplay failed`**：macOS 上无头跑 Chrome 截图时的显示链路报错，与 Hugo 无关。
- **`go.mod` 里的 `// indirect` 注释**：`hugo mod` 的产物，不影响构建。
- **`public/` 出现在 `git status`**：`.gitignore` 已排除；若被跟踪，说明是手动加进去的，删掉即可。

## 改完自检 {#verify}

```bash
for p in / /en/ /blog/ /notes/ /about/ /en/about/; do
  printf "%s " "$p"
  curl -m 3 -s -o /dev/null -w '%{http_code}\n' "http://127.0.0.1:1314$p"
done
```

全部 200 再提交。推送后由 GitHub Actions 自动构建部署，不需要本地跑生产构建。
