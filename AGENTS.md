# BridgeLi 博客项目规范

Hugo 博客，主题 PaperMod，部署到 GitHub Pages。本文件是 Codex 在本仓库工作时的项目规范。

## 文章结构（Page Bundle）

每篇文章一个目录，放在 `content/posts/` 下：

```
content/posts/2026-05-01-slug-name/       # 日期前缀 + 英文 slug
  index.md                                 # 文章内容，frontmatter 含完整 date 字段
  some-image.png                           # 配图，与文章同目录
```

- 目录名格式：`YYYY-MM-DD-slug-name`，日期前缀与 frontmatter 的 `date` 保持一致
- slug 和图片名：英文、小写、单词间用 `-` 连接
- 引用图片直接写文件名：`![desc](some-image.png)`，Hugo Page Bundle 自动处理
- 新文章日期用写作当天；整理系列文章时按阅读顺序安排时间戳，保证列表按日期倒序即为阅读顺序

## 图片

- 图片只放对应文章的 Page Bundle 目录内
- `static/` 只放站点级资源（favicon、robots.txt 等），不放文章图片

## 构建与发布

- 构建：`hugo`；校验：`hugo --quiet --cleanDestinationDir`（`public/` 已 gitignore）
- 本地预览：`hugo server`（自动覆盖 baseURL 为 localhost）
- baseURL：`https://bridgeli.cn/`
- 发布：推送到 main 分支，GitHub Actions 自动构建部署；**推送即上线，发布前需用户确认**
- 改动后必须本地构建通过再交付；涉及图片时检查渲染产物中无死链

## 不做的事

- 不用单文件模式的文章
- 不用年/月/日嵌套目录（URL 层级过深）
- 不把文章图片放 `static/`
