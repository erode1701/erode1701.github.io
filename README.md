# 侵蚀Emotion° · erode's Blog

个人技术博客与思考记录，基于 [Astro](https://astro.build) + [Fuwari](https://github.com/saicaca/fuwari) 构建，部署于 GitHub Pages。

🌐 **在线访问**：[https://erode1701.github.io/](https://erode1701.github.io/)

## 内容方向

主要记录 AI / Agent 工程实践、大模型原理、RAG 落地、深度学习笔记以及方法论与个人思考：

- **分类（5 类）**：`Agent` · `AI` · `思考与阅读` · `工程基础` · `深度学习`
- **常用标签（14 个）**：`Agent`、`Harness`、`Memory`、`Tool`、`Security`、`Agent架构`、`AI Native`、`LLM`、`RAG`、`工程实践`、`深度学习`、`方法论`、`思考`、`AI`

## 目录结构

```text
src/content/
├── posts/              # 博客文章（按年份归档）
│   ├── 2023/
│   │   ├── YYYY-MM-DD-名称.md
│   │   └── img/
│   ├── 2024/
│   ├── 2025/
│   └── 2026/
├── projects/           # 作品集项目
└── spec/               # 关于页面等站点内容
```

- 文章统一命名为 `YYYY-MM-DD-名称.md`，目录只按年份划分，不按体裁或主题嵌套。
- 图片统一放在对应年份的 `img/` 目录下，使用相对路径 `./img/...` 引用。

## 本地开发与写作

```bash
# 安装依赖
pnpm install

# 本地预览（默认 http://localhost:4321）
pnpm dev

# 新建文章（自动生成到 src/content/posts/YYYY/YYYY-MM-DD-名称.md）
pnpm new-post -- 文章名称

# 构建与检查
pnpm check
pnpm build
```

### Frontmatter 规范

```yaml
---
title: 文章标题
published: 2026-12-23
description: 一句话摘要
image: ./img/cover.webp # 可选
tags: [Agent, Tool]
category: Agent
draft: false
---
```

## 部署

推送到 `main` 分支后，由 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) 自动构建并发布到 GitHub Pages。

## License

基于 [Fuwari](https://github.com/saicaca/fuwari) 模板二次定制，站点代码遵循 [MIT License](LICENSE)；博客文章默认采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。
