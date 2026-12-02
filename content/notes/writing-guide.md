---
title: 手动追加博客与笔记
linkTitle: 追加文章
description: 以后自己新增一篇博客或一篇笔记，从建文件到推送上线的完整步骤与现场模板。
weight: 30
icon: fa-solid fa-pen-nib
search_keywords: [新增文章, 新增笔记, front matter, 双语, draft, hugo new, 发布]
---

## 先记住三条 {#principles}

1. **裸文件名是中文**，`.en.md` 是英文。成对创建，否则另一种语言的页面直接不存在。
2. **新建的文章默认是草稿**：`draft: true` 的页面只在 `hugo server -D` 下出现，线上不发布。要么删掉这一行，要么等写完再删。
3. **推送到 `main` 就上线**，GitHub Actions 自动构建。不需要本地跑生产构建，也不需要手动上传 `public/`。

## 一、新增一篇博客 {#blog}

### 1. 建两个文件 {#blog-create}

```bash
cd ~/Desktop/github/linhong-cn.github.io

# 文件名用英文短横线形式，会成为 URL：/blog/<slug>/
SLUG=my-new-post
touch content/blog/$SLUG.md
touch content/blog/$SLUG.en.md
```

> [!WARNING]
> `hugo new blog/xxx.md` **只会生成中文那一份**，不会自动补 `.en.md`，而且模板里带 `draft: true`。用 `touch` 两次更可控。

### 2. 中文文件的 front matter {#blog-fm-zh}

```yaml
---
title: 文章的中文标题
linkTitle: 侧栏短标题
date: 2026-12-03
lastmod: 2026-12-03
description: >-
  一两句话的摘要，会出现在列表页、搜索结果和社交分享卡片里。
  太长用折叠块换行，不要写成一行超长字符串。
author: 深圳砖工
categories: [折腾记录]
tags: [Hugo, OINK, 部署]
search_keywords: [关键词1, 关键词2, 英文别名]
---
```

### 3. 英文文件的 front matter {#blog-fm-en}

同样的 `date`、`lastmod`、`categories` 顺序，但标题、摘要、标签要翻译：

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

`date` 必须两边完全一致，否则中英文的年份归档和排序会错开到不同位置。

### 4. 正文 {#blog-body}

```markdown
> 一句话说明这篇讲什么，读者读完能做什么。

---

正文第一段。

## 小节标题 {#section-id}

内容。

### 子小节 {#sub-id}

内容。
```

两个约定：

- **每级标题都写显式锚点** `{#section-id}`，中英文用**同一个 ID**。这样深链在两种语言下都有效，对照视图也能对齐。
- 代码块标注语言并给标题，读者一眼知道是什么：

````markdown
```bash {title="本地预览"}
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```
````

### 5. 本地看一眼 {#blog-preview}

```bash
hugo server --bind 127.0.0.1 --port 1314 --appendPort=false
```

打开 <http://localhost:1314/blog/> 确认三件事：

- 文章出现在**正确的年份分组**下（归档按 `date` 自动分组，不需要手动归类）
- 点进去标题、摘要、标签正常
- 切到 `/en/blog/` 那一篇是英文，没有串语言

### 6. 推送 {#blog-push}

```bash
git add content/blog/my-new-post.md content/blog/my-new-post.en.md
git commit -m "post: 新文章标题"
git push origin main
```

## 二、新增一篇笔记 {#notes}

笔记和博客的区别只有两点：**没有 `date`**（用 `weight` 排序）、**放在 `content/notes/`**，`type: docs` 由栏目根 `cascade` 自动继承。

### 1. 建两个文件 {#note-create}

```bash
SLUG=some-note
touch content/notes/$SLUG.md
touch content/notes/$SLUG.en.md
```

### 2. front matter {#note-fm}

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

英文版把 `title` / `description` / `search_keywords` 翻译，`weight` 和 `icon` 保持一致。

**`weight` 每篇加 10 递增**：现有 10（Hugo 模块）、20（本地启动）、30（本页），下一篇写 `40`。数字小的排在上面。

### 4. 正文 {#note-body}

笔记不需要 `> 摘要` + `---` 那一段（博客才有），直接从 `## 标题 {#anchor}` 开始。侧栏和右侧大纲会自动生成。

### 5. 推送 {#note-push}

```bash
git add content/notes/some-note.md content/notes/some-note.en.md
git commit -m "notes: 新笔记标题"
git push origin main
```

## 三、检查清单 {#checklist}

推之前过一遍这七条，能挡掉 99% 的返工：

- [ ] 中英两个文件都建了，文件名只差 `.en`
- [ ] `date`（博客）在两边完全一致
- [ ] `draft: true` 已经删掉
- [ ] 标题都有 `{#anchor}`，中英文 ID 相同
- [ ] `description` 是一句话，没有写成整段
- [ ] **YAML 里的破折号 `—` 已加引号或改成折叠块 `>-`**（不加会让构建直接失败）
- [ ] `hugo server` 下中英两个页面都能打开

一次性验证整站有没有坏：

```bash
rm -rf /tmp/hugo-check
hugo --destination /tmp/hugo-check --logLevel warn
```

只输出页面统计、没有 WARN 就算通过。有告警要读——OINK 的配置写错往往只是告警并回退到默认值，构建照样「成功」。

## 四、发完之后 {#after}

```bash
# 看这次部署有没有成功
gh run list --workflow=github-pages.yaml --limit 3

# 等它跑完
gh run watch $(gh run list --workflow=github-pages.yaml --limit 1 \
  --json databaseId --jq '.[0].databaseId') --exit-status

# 线上确认
curl -s -o /dev/null -w '%{http_code}\n' https://linhong-cn.github.io/blog/my-new-post/
curl -s -o /dev/null -w '%{http_code}\n' https://linhong-cn.github.io/en/blog/my-new-post/
```

两个都 200 才算发出去。如果一直是旧内容，先查仓库 Settings → Pages → Source 是不是被改回了 `Deploy from a branch`（`legacy` 模式不会跑 Hugo，也不会报错）。

## 五、常见错误 {#errors}

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 英文页 404 | 只建了 `.md`，没建 `.en.md` | 补一个英文文件 |
| 中文页混进英文内容 | 文件名顺序写反了 | 中文放 `foo.md`，英文放 `foo.en.md` |
| 文章不出现 | `draft: true` 没删 | 删掉这一行 |
| 构建直接失败 | YAML 里有未加引号的 `—` | 用 `>-` 折叠块或给整行加引号 |
| 文章排到错误的年份 | 中英 `date` 不一致 | 两边改成同一天 |
| 推了但线上没变 | Pages 源被改回 legacy | 改回 `GitHub Actions` |
| 本地改了样式不生效 | `project.css` 有缓存 | 重启一次 `hugo server`，见[本地启动与排查]({{< relref "local-dev" >}}) |
