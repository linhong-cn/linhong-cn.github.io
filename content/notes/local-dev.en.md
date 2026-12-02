---
title: Running the Site Locally
linkTitle: Local Development
description: How to preview this site locally, the port convention, and how to debug a stuck hugo server.
weight: 20
icon: fa-solid fa-terminal
search_keywords: [hugo server, local preview, port, hugo_build.lock, troubleshooting]
---

## Start it {#start}

From the repository root:

```bash
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```

Then open <http://localhost:1314/>. It runs in Fast Render mode, so edits only rebuild what changed; add `--disableFastRender` to force full rebuilds.

The three commands you'll need:

| Goal | Command |
| --- | --- |
| Local preview | `hugo server --bind 127.0.0.1 --port 1314 --appendPort=false` |
| Build without serving | `hugo --destination /tmp/hugo-check` |
| Production build (same as CI) | `hugo --cleanDestinationDir --gc --minify --environment production` |

> [!NOTE]
> The port is fixed at **1314** because another Hugo project on this machine holds the default 1313. `--appendPort=false` keeps the port out of generated in-site links so paths match production.

## Stuck at "Start building sites …" {#stuck}

Symptom: it prints `Start building sites …` and the version, then hangs with no error, and `curl` against the local port returns 000.

It's almost never the config. Usually an older hugo process that was **suspended (`STAT` = `T`)** still holds `.hugo_build.lock` or the port, and the new `hugo server` waits on that lock.

Diagnose and fix:

```bash
# 1. Find processes in state T (suspended)
ps -o pid,stat,command -ax | grep "[h]ugo"

# 2. Kill them
kill -9 <PID> ...

# 3. Remove the stale lock
rm -f .hugo_build.lock

# 4. Start again
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```

Check who is listening on the port:

```bash
lsof -nP -iTCP:1314 -sTCP:LISTEN
```

Confirm the build itself is healthy (no server, so no lock involved):

```bash
hugo --destination /tmp/hugo-check --logLevel info
```

If that finishes in about a second with page counts, the theme, config and content are fine and the problem is only the lock or the port.

## Common noise {#noise}

- **`CVDisplayLinkCreateWithCGDisplay failed`**: a macOS display-link warning from headless Chrome screenshots; unrelated to Hugo.
- **`// indirect` comments in `go.mod`**: produced by `hugo mod`, harmless.
- **`public/` showing up in `git status`**: `.gitignore` already excludes it; if it's tracked, it was added by hand — remove it.

## Verify after editing {#verify}

```bash
for p in / /en/ /blog/ /notes/ /about/ /en/about/; do
  printf "%s " "$p"
  curl -m 3 -s -o /dev/null -w '%{http_code}\n' "http://127.0.0.1:1314$p"
done
```

Everything 200 before you commit. GitHub Actions builds and deploys after push, so no local production build is needed.
