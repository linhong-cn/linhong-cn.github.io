# 深圳砖工 · 个人站交接文档

> 用 Hugo + OINK 搭建的中英双语个人站。本文档面向接手的人或未来的自己：**站点是什么、文件在哪、怎么改、怎么发布、哪些还没填**。

- 线上地址：<https://linhong-cn.github.io/>
- 仓库：<https://github.com/linhong-cn/linhong-cn.github.io>
- 主分支：`main`（推送即自动构建发布）
- 文档更新：2026-12-02，对应提交 `4081039`

---

## 1. 技术栈

| 项目 | 值 | 说明 |
| --- | --- | --- |
| 生成器 | Hugo v0.171.0 | 只用 Go 拉模块，**不需要 Node / npm / Sass** |
| 主题 | OINK `v1.8.0` | 硬分叉自 Docsy；版本固定在 `go.mod`，不跟踪 `main` |
| 语言 | 中文（默认，`/`）+ 英文（`/en/`） | 见下方「双语命名规则」，**最容易踩坑的地方** |
| 托管 | GitHub Pages | 由 GitHub Actions 构建，`build_type=workflow` |
| 本地预览 | `http://localhost:1314/` | 1313 常被其他项目占用，脚本里固定用 1314 |

主题上手文档：<https://oink.pgsty.com/zh/docs/>

---

## 2. 目录与职责

```filetree {title="linhong-cn.github.io/"}
- .github/workflows/github-pages.yaml   # CI：构建 + 发布（不要随意删）
- hugo.yml                              # 唯一站点配置：标题、语言、菜单、外观、搜索、输出
- go.mod / go.sum                       # 固定 OINK 版本，必须一起提交
- .gitignore                            # 排除 public/ resources/ .hugo_build.lock .hugo_cache/
- content/
  - _index.md / _index.en.md            # 首页（内容在 data/home/，这里只放标题描述）
  - about.md / about.en.md              # 关于页（简介、项目、联系方式）
  - blog/
    - _index.md / _index.en.md          # 博客栏目根：type: blog、卡片索引
    - *.md / *.en.md                    # 文章，成对出现
  - notes/
    - _index.md / _index.en.md          # 笔记栏目根：type: docs + sidebar_root_for: self
    - *.md / *.en.md                    # 长期笔记
- data/
  - home/zh.yaml / en.yaml              # 首页落地页分区（hero / cards / cta）
  - footer/zh.yaml / en.yaml            # 页脚链接列
- layouts/blog/list.html                # 本站覆盖：博客列表按年份分段
- assets/css/project.css                # 本站覆盖：年份标题样式
- static/images/avatar.png              # 站点 Logo（GitHub 头像）
- static/images/social-card.png         # 社交分享图 1200×630
```

`themes/`、`i18n/` 是 `hugo new site` 的残留空目录，**没有纳入 Git**，可以忽略。
只保留真正有内容的两个覆盖目录：`layouts/blog/` 与 `assets/css/`。

---

## 3. 双语命名规则（重要）

默认语言是中文，所以：

| 文件 | 语言 | URL |
| --- | --- | --- |
| `content/blog/foo.md` | 中文 | `/blog/foo/` |
| `content/blog/foo.en.md` | 英文 | `/en/blog/foo/` |

**裸文件名 = 中文**，`.en.md` = 英文。写反了会导致该语言页面缺失，或两种语言内容混在一起。新增文章时务必成对创建。

`weight`、`date`、`aliases` 这类影响路由或排序的字段，两种语言要保持一致；`title`、`description`、`tags`、正文要翻译；命令、配置键、URL、版本号不翻译。

---

## 4. 常用命令

```bash {title="本地预览"}
hugo serve --bind 127.0.0.1 --port 1314 --appendPort=false --disableFastRender
```

```bash {title="生产构建（与 CI 一致）"}
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production \
  --printPathWarnings --baseURL "https://linhong-cn.github.io/"
```

构建以 `Total in …` 结尾且**没有 WARN / ERROR** 才算通过。OINK 的坑是：配置写错只会告警并回退，构建照样成功，所以必须读告警。

```bash {title="确认主题版本"}
hugo mod graph | grep github.com/pgsty/oink
```

```bash {title="发布"}
git add -A && git commit -m "docs: ..." && git push origin main
```

推送后无需其他操作，Actions 会自动构建并发布。

---

## 5. 发布链路

1. `push` 到 `main` → 触发 `.github/workflows/github-pages.yaml`。
2. 工作流：检出 → 装 Go → `configure-pages` 算 `baseURL` → 装 Hugo → `go mod download` → `hugo` 构建 → 上传 `public/` 作为 Pages artifact。
3. `deploy-pages` 发布到 <https://linhong-cn.github.io/>。

**关键前提**：仓库 Settings → Pages → Build and deployment → Source 必须是 **GitHub Actions**。
如果被改回 `legacy`（直接发布分支文件），Pages 不会运行 Hugo，线上会保持旧内容、所有子路径 404，而且**不会报错**。

查状态：

```bash
gh run list --workflow=github-pages.yaml --limit 3
gh run watch <run-id> --exit-status
```

---

## 6. 站点配置速查（`hugo.yml`）

| 配置 | 当前值 | 作用 |
| --- | --- | --- |
| `baseURL` | `https://linhong-cn.github.io/` | 用户站点，根路径 |
| `defaultContentLanguage` | `zh` | 中文在根路径 |
| `params.logo` | `images/avatar.png` | 顶栏 / 侧栏 / 页脚同款图标 |
| `params.ui.preset` | `paper` | 默认外观 |
| `params.ui.preset_menu` | paper, slate, github, ink, news, terminal | 外观菜单六套风格 |
| `params.ui.dark_mode` | `true` | 开启深色模式 + 切换控件 |
| `params.ui.blog_index` | `cards` | 博客卡片网格索引 |
| `params.ui.section_index` | `cards` | 各栏目首页卡片 |
| `params.ui.docs_section` | `notes` | 文档外壳的栏目名（本站在 `notes/`） |
| `params.offline_search` | `true` | 浏览器端全文搜索 |
| `outputs` | 含 `markdown`、`LLMS`、`RSS`、`print` | 每页 `.md`、`llms.txt`、订阅源 |
| `taxonomies` | `tags` / `categories` | 标签与分类 |

改外观、菜单、搜索细节请对照文档：`customize/brand/`、`customize/navigation/`、`customize/search/`。

---

## 7. 内容维护

### 新增一篇文章

1. 建 `content/blog/<slug>.md`（中文）与 `content/blog/<slug>.en.md`（英文）。
2. front matter 至少写：`title`、`date`、`description`、`author`、`categories`、`tags`。
3. 标题加显式锚点 `## 小节 {#section-id}`，两种语言用**相同 ID**，方便深链与对照视图。

### 新增一篇笔记

放在 `content/notes/`，`type` 由栏目根 `cascade` 继承为 `docs`，自动获得侧栏与右侧大纲。用 `weight` 以 10 递增排序。

### 博客的年份分组

`/blog/` 列表页由 `layouts/blog/list.html` 渲染：按年份从新到旧分段，每年一个标题（附该年篇数），下面是该年的全部文章，**不分页**。文章多了也只有一个页面，用浏览器查找即可。

- 想改回主题默认的卡片 + 分页：删掉 `layouts/blog/list.html`（以及 `assets/css/project.css` 里可留可删）。
- 想换每年的排列形式：`layouts/blog/list.html` 里读 `blog_index`，四种取值都支持——`table`（表格归档）、`list`（水平条目）、`gallery`（封面画廊）、其它（卡片网格）。`blog_index` 仍从 `hugo.yml` 的 `params.ui.blog_index` 或栏目 front matter 读，`blog_gallery` 也照常生效。
- 该模板只作用于 `type: blog` 的栏目，笔记（`docs`）不受影响。
- **升级主题后要复查这个文件**：OINK 官方版没有年份分组（文档原文是「按时间倒序，不按年份分组」，最接近的是 `blog_index: table` 归档视图），年份分段是本站自有的覆盖，依赖主题的 `shell/blog-card.html`、`shell/blog-row.html`、`shell/blog-gallery.html` 三个 partial 的参数不变。升级前按 <https://oink.pgsty.com/zh/docs/admin/upgrade/> 的清点清单把它归为「业务专属的交互」，逐个核对参数。

### 改首页

改 `data/home/zh.yaml` 和 `data/home/en.yaml` 里的 `hero` / `cards` / `cta`。站内链接写不带前导斜杠的路径（如 `blog/`），主题会补语言前缀。

### 换头像

覆盖 `static/images/avatar.png` 即可（`params.logo` 已指向它）。

---

## 8. 待替换的占位内容

| # | 位置 | 现状 | 需要做什么 |
| --- | --- | --- | --- |
| 1 | 首页 Hero、`data/footer/*.yaml`、`content/about*.md` | 已填 B站 / 知乎 / GitHub / 微信公众号（`sz_brickwork`） | X 已移除；改账号时同时改这三处 |
| 2 | ~~`params.author.email`~~ | 已移除占位邮箱，联系方式走社交账号 | 如需邮箱再加回 `author.email` 与 `about*.md` |
| 3 | `static/images/social-card.png` | 已补 1200×630 分享图（`hugo.yml` 的 `params.images` 指向它） | 想改文案就改图后同名覆盖 |
| 4 | `content/blog/small-apps*`、`weekend-experiments*` | 占位示例正文 | 替换为真实文章或删除 |
| 5 | `content/blog/word-app-lessons*` | 占位，基于真实项目写的框架 | 补充真实细节 |
| 6 | `content/notes/hugo-modules*` | 占位备忘 | 按真实经验扩写 |
| 8 | `content/notes/local-dev*` | 本地启动与排查备忘（新增） | 改命令或端口时同步更新 |
| 9 | `content/notes/writing-guide*` | 手动追加博客/笔记的操作手册（新增） | 改 front matter 约定或流程时同步更新 |
| 7 | `content/about*.md` 的项目列表 | 深词光、樱词光信息取自 GitHub 简介 | 项目状态变化时同步更新 |

---

## 9. 已知坑

- **双语后缀写反**：裸 `.md` 是中文。写错会出现「英文页 404」或「中文页混入英文」。
- **YAML 里的破折号**：`description: ... — ...` 这种未加引号的破折号会被解析成映射，构建直接失败。用 `>-` 折叠块或加引号。
- **Pages 源被改回 legacy**：构建不报错，但线上是旧内容。
- **`.git/refs/heads/main.lock` 残留**：某些编辑器/终端卡住提交时会出现，确认无 git 进程后删掉即可。
- **端口 1313 被占用**：本机其他 Hugo 项目占用，本站固定用 1314。
- **`hugo server` 卡在 “Start building sites …” 不动**：多半是以前被挂起（`STAT` 为 `T`）的 hugo 进程还占着 `.hugo_build.lock` 或端口。用 `ps -o pid,stat,command -ax | grep "[h]ugo"` 找出来，`kill -9` 掉，再 `rm -f .hugo_build.lock` 重开。
- **新增 `assets/css/project.css` 后不生效**：`head-css.html` 用了 `partialCached`，缓存键不含文件列表。建好这些文件后重启一次 `hugo server`，之后改内容会正常热更新。
- **`public/` 不能进 Git**：`.gitignore` 已排除，CI 会自己构建。
- **`go.mod` 里的 `// indirect` 注释**：属于 `hugo mod` 的产物，不影响构建，无需处理。

---

## 10. 验收清单

发布后逐项确认（全部应为 200）：

```bash
for p in / /en/ /blog/ /en/blog/ /notes/ /about/ /en/about/ \
         /index.xml /en/blog/index.xml /llms.txt /en/llms.txt \
         /index.md /images/avatar.png; do
  curl -s -o /dev/null -w "$p:%{http_code}\n" "https://linhong-cn.github.io$p"
done
```

再核对标题确实来自新站点：

```bash
curl -s https://linhong-cn.github.io/    | grep -o '<title>[^<]*</title>'   # 深圳砖工
curl -s https://linhong-cn.github.io/en/ | grep -o '<title>[^<]*</title>'   # Brick Worker
```

浏览器里还应检查：深浅色切换、外观六套预设、搜索能命中中文与英文、语言切换、手机宽度下侧栏变抽屉。

---

## 11. 许可与署名

- 站点内容：© 2026 Brick Worker。
- 主题 OINK 以 Apache-2.0 发布，上游为 Docsy；升级时只改 `go.mod` 里的标签，不要改模块缓存里的主题文件。
- 仓库根目录保留了原 `LICENSE`。
