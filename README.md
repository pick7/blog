# Pick7's Notes

基于 Jekyll 的全静态 Markdown 笔记项目，通过 GitHub Pages 自动部署。

## 项目结构

```
├── _config.yml          # Jekyll 配置
├── _layouts/            # 页面布局模板
│   ├── default.html     # 基础布局
│   └── note.html        # 笔记页布局
├── _notes/              # 笔记集合（Markdown）
├── assets/css/          # 样式文件
├── index.md             # 首页
└── README.md
```

## 添加新笔记

在 `_notes/` 目录下创建 `.md` 文件，包含以下 front matter：

```yaml
---
title: "笔记标题"
date: 2026-03-06
tags: [标签1, 标签2]
source: "https://原文链接（可选）"
---

正文内容...
```

## 本地预览

```bash
gem install jekyll bundler
jekyll serve
```

访问 `http://localhost:4000` 查看效果。
