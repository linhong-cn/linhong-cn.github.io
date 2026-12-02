---
title: Publishing an OINK Site to GitHub Pages with Actions
linkTitle: Actions Deploy
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  Hugo sources in a repository do not become a website on their own: switch Pages
  from legacy to an Actions workflow and one push to main ships the site.
author: Brick Worker
categories: [Tinkering]
tags: [OINK, Hugo, GitHub Pages, CI]
search_keywords: [GitHub Actions, GitHub Pages, OINK deployment, build_type, legacy, workflow]
---

> Learn the difference between the two GitHub Pages build modes, ship a Hugo site with one Actions workflow, then verify the live output path by path.

---

This repository holds Hugo sources: `hugo.yml`, `go.mod`, `content/`, `data/`. But sources in a repository are not a website. After the first push the live site still showed the old page and `/en/`, `/blog/` were all 404. The cause was the Pages build mode.

## The problem: Pages only publishes files {#problem}

The repository was on `build_type: legacy`, which means "publish a branch directory". It copies whatever sits in the `main` root straight to the CDN and never runs `hugo`. So:

- `content/*.md` stay plain text; nothing renders them to HTML;
- the home page was still the test `index.html` created by hand;
- deleting that file left the home page with nothing at all.

The site only exists after `hugo` runs. A Hugo Module theme also needs Go to fetch `github.com/pgsty/oink`, and legacy mode provides neither.

## The fix: build in Actions {#solution}

OINK's [deployment docs](https://oink.pgsty.com/zh/docs/admin/deploy/) ship a ready workflow: install Go, fetch the module, build with Hugo, upload `public/` as a Pages artifact, and let `deploy-pages` publish it. No `gh-pages` branch.

Put the file at `.github/workflows/github-pages.yaml`:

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

Settings that are easy to miss:

- **`GOWORK: off` and `HUGO_MODULE_WORKSPACE: off`**: if the CI machine happens to have a sibling Go workspace, the build will use it and diverge from production.
- **`setup-go` before Hugo**: the theme installs as a Hugo Module, so `hugo` needs Go to fetch it.
- **`--baseURL` from `configure-pages`**: GitHub computes the site address, so you never hand-write it.
- **The three `permissions`**: `pages: write` and `id-token: write` are the deployment API's credentials.

1. Get the live site back to a state that actually has content, and confirm the build command works locally.
2. In Settings → Pages → Build and deployment, set Source to **GitHub Actions**.
3. Push `main` once and watch the first run on the Actions tab.
{.steps}

## Verify {#verify}

Run the same command locally before handing it to CI:

```bash {title="Terminal"}
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production \
  --printPathWarnings --baseURL "https://linhong-cn.github.io/"
```

The build passes only when it ends with `Total in …` and no warnings. Once deployed, confirm with a batch of status codes:

```bash {title="Terminal"}
for p in / /en/ /blog/ /notes/ /about/ /llms.txt /index.md /images/avatar.png; do
  curl -s -o /dev/null -w "$p:%{http_code}\n" "https://linhong-cn.github.io$p"
done
```

After everything returns `200`, check the titles and assets really come from the new site and not a cached old home page:

```bash {title="Terminal"}
curl -s https://linhong-cn.github.io/    | grep -o '<title>[^<]*</title>'
curl -s https://linhong-cn.github.io/en/ | grep -o '<title>[^<]*</title>'
```

## Summary {#summary}

Sources live in the repository, `public/` stays out of Git, and CI builds and publishes. Upgrading OINK is a change to the tag in `go.mod`; shipping an article is a `git push`.

One judgement worth keeping: a successful build is not a successful deploy. `legacy` mode never errors; it just quietly publishes the wrong thing.
