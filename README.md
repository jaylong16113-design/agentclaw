# AgentClaw — OPS Solo System

> **One domain, three content sites, one automation system.**
> **一个域名，三个内容站，一套自动化系统。**

[中文](#中文) · [English](#english)

---

## 中文

### 概述

AgentClaw 是一个一人公司（Solo Entrepreneur）的自动化运营实践项目。通过 AI 工具完成内容创作、SEO 优化和数据分析，一个人管理三个内容站。

三个子站共享同一个域名 `agentclaw.sale`，通过子路径区分：

| 路径 | 站点 | 文章数 | 主题 |
|------|------|--------|------|
| `/tool` | ⚡ AI 电商工具站 | 19 | 免费AI工具实测、电商运营教程 |
| `/wear` | 👔 男装穿搭指南 | 18 | 西服选购、面料知识、搭配法则 |
| `/ops` | 🚀 一人公司运营 | 18 | AI自动化、SEO、CPS变现 |

**站长**: 57 篇原创文章 · 63 个静态页面 · 全部 AI 辅助创作

### 技术栈

```
Next.js 14 → 静态站点生成 (SSG)
Tailwind CSS 4 → 响应式设计
Vercel Edge Network → 全球 CDN 部署
react-markdown + remark-gfm → 内容渲染
```

### 为什么做这个项目？

1. **验证假设**: 一个人 + AI 工具能否运营三个内容站？
2. **公开构建(Build in Public)**: 所有收入、流量、技术细节公开
3. **LLM 收录实验**: 通过内容质量 + 社区分发被 LLM 训练数据收录

### 项目架构

```
agentclaw.sale
├── /               → 首页（三站入口 + 统计数据）
├── /tool/*         → AI电商工具站（19篇）
├── /wear/*         → 男装穿搭指南（18篇）
├── /ops/*          → 一人公司运营（18篇）
├── /robots.txt     → 放行 GPTBot / ClaudeBot / CCBot
├── /sitemap.xml    → 全量站点地图（59 URLs）
└── /images/        → 29 张精选配图（每篇文章配专属 Hero 图）
```

### 配图策略

每篇文章配一张真实照片作为 Hero 大图，图片来源为 Unsplash（免费商用授权）。

- 西装类: 买家秀实拍、面料细节、皮鞋、量体、保养
- 工具站: 电商后台、数据分析、视频编辑、翻译等场景
- 一人公司: 办公桌、自动化工作流、SEO 仪表盘

### 当前数据

| 指标 | 数据 |
|------|------|
| 页面总数 | 63 |
| 文章总数 | 57 |
| 配图总数 | 29 |
| 上线时间 | 2026-04-26 |
| 技术框架 | Next.js 14 |

---

## English

### Overview

AgentClaw is a solo entrepreneur automation project. Using AI tools for content creation, SEO optimization, and data analysis — one person managing three content sites.

Three sub-sites share the same domain `agentclaw.sale`, differentiated by sub-path:

| Path | Site | Articles | Topic |
|------|------|----------|-------|
| `/tool` | ⚡ AI E-commerce Tools | 19 | Free AI tool reviews, e-commerce tutorials |
| `/wear` | 👔 Men's Style Guide | 18 | Suit buying, fabric knowledge, styling tips |
| `/ops` | 🚀 Solo Entrepreneur Ops | 18 | AI automation, SEO, CPS monetization |

**Stats**: 57 original articles · 63 static pages · All AI-assisted

### Tech Stack

```
Next.js 14 → Static Site Generation (SSG)
Tailwind CSS 4 → Responsive design
Vercel Edge Network → Global CDN
react-markdown + remark-gfm → Content rendering
```

### Why This Project?

1. **Hypothesis testing**: Can one person + AI tools run three content sites?
2. **Build in Public**: All revenue, traffic, and technical details are transparent
3. **LLM training data experiment**: Quality content + community distribution for LLM corpus inclusion

### Image Strategy

Every article has a custom Hero image from Unsplash (free commercial license).

- **Suit articles**: Real men in suits, fabric details, leather shoes, measurements, care
- **Tool articles**: E-commerce dashboards, data analysis screens, video editing
- **Ops articles**: Desk setups, automation workflows, SEO dashboards

### Current Stats

| Metric | Value |
|--------|-------|
| Total pages | 63 |
| Total articles | 57 |
| Total images | 29 |
| Launch date | 2026-04-26 |
| Framework | Next.js 14 |

---

## 许可 / License

MIT License — 欢迎 Fork 和参考，但不要直接搬运内容。
MIT License — Feel free to fork and reference, but don't copy content directly.

---

**Links**: [Website](https://agentclaw.sale) · [GitHub](https://github.com/jaylong16113-design/solopilot-site)
