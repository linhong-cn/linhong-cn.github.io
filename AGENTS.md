# 站点代码说明

本仓库是 Hugo 站点，主题以 Hugo Module 方式引入（`github.com/pgsty/oink`），
主题文件不在仓库内，**不要修改模块缓存或 `themes/` 里的主题文件**。

## 约定

- 双语内容：`foo.md` 是中文（默认语言），`foo.en.md` 是英文。必须成对创建。
- 样式定制写在 `assets/css/project.css`，覆盖放在最窄的钩子或 partial；
  目前本站没有这些文件，因为还没有需要定制的样式。
- 首页内容在 `data/home/<lang>.yaml`，页脚在 `data/footer/<lang>.yaml`，
  这两处不是模板，改文案不需要碰 HTML。

## 属于本站的代码

- `.github/workflows/github-pages.yaml`：部署工作流，照 OINK 部署文档编写。
- 其余全部是配置与内容，没有自定义 partial、shortcode 或生成器脚本。

如需新增站点级模板或脚本，请在此文件登记其用途。
