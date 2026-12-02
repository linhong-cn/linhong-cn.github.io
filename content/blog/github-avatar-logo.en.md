---
title: Putting My GitHub Avatar on the Site
linkTitle: GitHub Avatar Logo
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  Following the OINK branding docs, download a GitHub avatar into the site's static
  directory and turn it into the navbar and footer logo with one line of config.
author: Brick Worker
categories: [Tinkering]
tags: [OINK, Hugo, branding]
search_keywords: [GitHub avatar, OINK logo, params.logo, static images, branding]
---

> Learn OINK's logo setup and turn a GitHub avatar into the site identity: download the image, write one config line, then verify the build and rendered pages.

---

We replaced this site's logo with my GitHub profile picture. It's pure site configuration: the image lives in `static/`, the path goes in `hugo.yml` under `params.logo`, and no theme files are touched.

## Get the image {#prepare-image}

OINK reads the logo from the site's `assets/` or `static/` directory. We use `static/` here: files are published as-is and the path stays obvious.

First get the avatar URL from the GitHub API, then download a 256×256 PNG into `static/images/`:

```bash {title="Terminal"}
mkdir -p static/images
curl -fsSL 'https://avatars.githubusercontent.com/u/360903319?v=4&s=256' \
  -o static/images/avatar.png
file static/images/avatar.png
```

The result should be `PNG image data, 256 x 256`. That's much larger than the 22px navbar icon, so it also holds up in the footer and on high-density screens.

> [!NOTE]
> No theme files are involved. OINK is a Hugo module: edits inside the module cache or theme directory get overwritten on upgrade, while site-owned images and config live with the repository.

## Write the config {#configure}

Per the [branding docs](https://oink.pgsty.com/zh/docs/customize/brand/), `params.logo` is the path to a square icon shared by the navbar, sidebar top, and footer. Add one line under `params` in `hugo.yml`:

```yaml {title="hugo.yml"}
params:
  logo: images/avatar.png
  offline_search: true
  # everything else stays the same
```

The path is relative to `static/` (or `assets/`), so the actual file is `static/images/avatar.png`. The avatar is legible in both light and dark modes, so no separate dark image is needed; if you swap in a low-contrast image, consider an SVG with embedded styles for system color schemes.

1. Download the avatar to `static/images/avatar.png`.
2. Set `params.logo` in `hugo.yml`.
3. Build and confirm it appears in the navbar and footer in the browser.
{.steps}

## Verify {#verify}

Build the way production does and check for unexpected warnings:

```bash {title="Terminal"}
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings
```

Then confirm the logo appears in the generated HTML and the image is served:

```bash {title="Terminal"}
grep -o -E '<img[^>]*(avatar|logo)[^>]*>' public/index.html | head -5
curl -s -o /dev/null -w 'avatar:%{http_code} type:%{content_type}\n' \
  http://localhost:1314/images/avatar.png
```

You should see an `<img>` with `src=/images/avatar.png` and `class=td-nav-logo`; a `avatar:200 type:image/png` response means the image was published correctly.

## Summary {#summary}

Changing the avatar took two things: an image in `static/images/` and one `params.logo` line. OINK renders it in the navbar and footer; to change it later, overwrite the image or change the path.

This was also a small check on the workflow: read the config key in the docs before editing, then consider it done only when the build has no warnings and the new image really shows up on the page.
