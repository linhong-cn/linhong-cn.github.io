---
title: Adding a Post or a Note by Hand
linkTitle: Adding Content
description: The full path from creating files to going live, with ready-to-copy front matter for a post and a note.
weight: 30
icon: fa-solid fa-pen-nib
search_keywords: [new post, new note, front matter, bilingual, draft, hugo new, publish]
---

## Three rules to remember {#principles}

1. **A bare file name is Chinese**; `.en.md` is English. Create them as a pair, or the other language simply has no page.
2. **New content is a draft**: a page with `draft: true` only appears under `hugo server -D` and is never published. Delete the line, or delete it once the piece is finished.
3. **Pushing to `main` publishes it.** GitHub Actions builds automatically. No local production build and no manual upload of `public/`.

## 1. Add a blog post {#blog}

### Create two files {#blog-create}

```bash
cd ~/Desktop/github/linhong-cn.github.io

# Use a lowercase hyphenated name: it becomes /blog/<slug>/
SLUG=my-new-post
touch content/blog/$SLUG.md
touch content/blog/$SLUG.en.md
```

> [!WARNING]
> `hugo new blog/xxx.md` **only creates the Chinese file**, does not add `.en.md`, and stamps `draft: true`. Two `touch` calls are more predictable.

### Front matter for the Chinese file {#blog-fm-zh}

```yaml
---
title: 文章的中文标题
linkTitle: 侧栏短标题
date: 2026-12-03
lastmod: 2026-12-03
description: >-
  一两句话的摘要，会出现在列表页、搜索结果和社交分享卡片里。
author: 深圳砖工
categories: [折腾记录]
tags: [Hugo, OINK, 部署]
search_keywords: [关键词1, 关键词2, 英文别名]
---
```

### Front matter for the English file {#blog-fm-en}

Same `date`, `lastmod` and category order; translate the title, summary and tags:

```yaml
---
title: The English Title of This Post
linkTitle: Sidebar Label
date: 2026-12-03
lastmod: 2026-12-03
description: >-
  A one or two sentence summary. It shows up in the list page, search
  results and the social share card.
author: Brick Worker
categories: [Tinkering]
tags: [Hugo, OINK, Deployment]
search_keywords: [keyword one, keyword two, 中文别名]
---
```

`date` must match exactly on both sides, otherwise the two languages land in different year groups.

### Body {#blog-body}

```markdown
> One sentence saying what this covers and what the reader can do after.

---

First paragraph.

## Section title {#section-id}

Text.

### Subsection {#sub-id}

Text.
```

Two conventions:

- **Give every heading an explicit anchor** `{#section-id}`, and use the **same ID** in both languages. Deep links then work in either language and the side-by-side view stays aligned.
- Label code blocks with a language and a title:

````markdown
```bash {title="local preview"}
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```
````

### Check it locally {#blog-preview}

```bash
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```

Open <http://localhost:1314/blog/> and confirm three things:

- the post lands in the **right year group** (grouping comes from `date`, no manual filing)
- its title, summary and tags render
- `/en/blog/` shows the English version, not the Chinese one

### Publish {#blog-push}

```bash
git add content/blog/my-new-post.md content/blog/my-new-post.en.md
git commit -m "post: new post title"
git push origin main
```

## 2. Add a note {#notes}

A note differs in two ways: **no `date`** (order comes from `weight`), and it lives in `content/notes/`, where the section root's `cascade` gives it `type: docs`.

### Create two files {#note-create}

```bash
SLUG=some-note
touch content/notes/$SLUG.md
touch content/notes/$SLUG.en.md
```

### Front matter {#note-fm}

```yaml
---
title: 笔记标题
linkTitle: 侧栏短标题
description: 这篇笔记解决什么问题，一句话。
weight: 40
icon: fa-solid fa-book
search_keywords: [关键词, 别名]
---
```

Translate `title`, `description` and `search_keywords` for the English file; keep `weight` and `icon` identical.

**Increase `weight` by 10 per note**: 10 (Hugo modules), 20 (local development), 30 (this page), so the next one is `40`. Lower numbers sort first.

### Body {#note-body}

Notes skip the `> summary` + `---` block that posts use and start straight at `## Heading {#anchor}`. The sidebar and right-hand outline are generated for you.

### Publish {#note-push}

```bash
git add content/notes/some-note.md content/notes/some-note.en.md
git commit -m "notes: new note title"
git push origin main
```

## 3. Checklist {#checklist}

Run through these seven before pushing; they catch almost every rework:

- [ ] both files exist, names differ only by `.en`
- [ ] `date` (posts) identical on both sides
- [ ] `draft: true` removed
- [ ] every heading has an `{#anchor}`, same ID in both languages
- [ ] `description` is one sentence, not a paragraph
- [ ] **an em dash `—` in YAML is quoted or folded with `>-`** (an unquoted one fails the build)
- [ ] both language pages open under `hugo server`

One command to prove nothing else broke:

```bash
rm -rf /tmp/hugo-check
hugo --destination /tmp/hugo-check --logLevel warn
```

Page counts and no WARN means it passed. Read the warnings: a wrong OINK value often just warns and falls back to the default, and the build still "succeeds".

## 4. After publishing {#after}

```bash
# did this deployment succeed?
gh run list --workflow=github-pages.yaml --limit 3

# wait for it
gh run watch $(gh run list --workflow=github-pages.yaml --limit 1 \
  --json databaseId --jq '.[0].databaseId') --exit-status

# confirm live
curl -s -o /dev/null -w '%{http_code}\n' https://linhong-cn.github.io/blog/my-new-post/
curl -s -o /dev/null -w '%{http_code}\n' https://linhong-cn.github.io/en/blog/my-new-post/
```

Both 200 means it is live. If the site keeps serving old content, check Settings → Pages → Source: on `Deploy from a branch` (`legacy`) Hugo never runs and nothing errors.

## 5. Common mistakes {#errors}

| Symptom | Cause | Fix |
| --- | --- | --- |
| English page 404 | only `.md` was created | add the `.en.md` file |
| Chinese page shows English | file suffix order reversed | Chinese in `foo.md`, English in `foo.en.md` |
| Post never appears | `draft: true` left in place | delete the line |
| Build fails outright | unquoted `—` in YAML | fold with `>-` or quote the value |
| Post lands in the wrong year | `date` differs between languages | use the same day on both |
| Pushed but nothing changed | Pages source is legacy | switch back to `GitHub Actions` |
| Style edits do nothing locally | `project.css` cache | restart `hugo server`, see [Running the Site Locally]({{< relref "local-dev" >}}) |
