# 站点代码说明

本仓库是 Hugo 站点，主题以 Hugo Module 方式引入（`github.com/pgsty/oink`），
主题文件不在仓库内，**不要修改模块缓存或 `themes/` 里的主题文件**。

## 约定

- 双语内容：`foo.md` 是中文（默认语言），`foo.en.md` 是英文。必须成对创建。
- 样式定制写在 `assets/css/project.css`，覆盖放在最窄的钩子或 partial。
- 首页内容在 `data/home/<lang>.yaml`，页脚在 `data/footer/<lang>.yaml`，
  这两处不是模板，改文案不需要碰 HTML。

## 属于本站的代码

- `.github/workflows/github-pages.yaml`：部署工作流，照 OINK 部署文档编写。
- `layouts/blog/list.html`：覆盖主题的博客列表页，按年份分段（每年一个
  标题 + 文章数），不再分页。站内所有 `type: blog` 的栏目都用它
  （目前只有 `/blog/`）。想恢复主题默认的卡片 + 分页，删掉这个文件即可。
- `assets/css/project.css`：年份标题的样式。主题没有年份归档的样式钩子，
  这部分规则（`.td-blog-year*`）是本站自有的。
- 其余全部是配置与内容，没有自定义 shortcode 或生成器脚本。

如需新增站点级模板或脚本，请在此文件登记其用途。
