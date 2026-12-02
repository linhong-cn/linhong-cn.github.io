---
title: "Where to put images in a Hugo site: static/, not public/"
linkTitle: Images go in static
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  A lesson learned: dropping an image into public/ means it gets wiped on every build.
  Notes on what static/, content/, and assets/ are each for, and how to reference
  images in posts.
author: Brick Worker Shenzhen
categories: [Projects]
tags: [OINK, Hugo, static, images]
search_keywords: [Hugo, static, public, image path, OINK]
type: docs
---

When adding an illustration to a blog post, I dropped the image into `public/images/token_image/` — and it 404'd after the build. Recording the fix here so I never repeat it.

## public/ is not for anything

`public/` is Hugo's **build output directory**: every `hugo` run rebuilds it. Anything placed there:

- is not tracked by Git (`.gitignore` covers it)
- is not deployed by GitHub Pages (deployment re-runs the build in Actions)
- disappears the next time you run `hugo` locally

Putting an image there means it will never ship.

## Where images belong

| Directory | Purpose | URL path |
| --- | --- | --- |
| `static/` | Static files copied verbatim to the site root (plain images, fonts, downloads) | `/` + relative path |
| `assets/` | Resources processed by Hugo (CSS, JS, images piped) | generated via relref/ref |
| `content/` | Post content; images may sit in subdirectories next to posts | relative path |

Convention on this site: post illustrations go in `static/images/`, referenced from post bodies with an absolute path:

```markdown
![Caption](/images/token_image/Xing4.1-Preview.png)
```

That way the Chinese and English versions of a post share the same image, and the path does not shift when switching languages.

## Troubleshooting checklist

When an image 404s, check in order:

1. The file is under `static/`, not `public/`
2. The reference is `/images/...` (site root), not `static/images/...`
3. Filename spelling matches; `.png` not `.jpg/.jpeg`; watch capitalization
4. Run `hugo server` locally and confirm the URL loads in a browser before commit and push

> [!NOTE]
> The theme is OINK (Hugo Module) and its files are not in this repo — never drop images into `themes/`.