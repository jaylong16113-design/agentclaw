# Architecture

```
agentclaw.sale
│
├── /                    → 首页 (SSG)
│   ├── Hero 深色渐变区
│   ├── 统计卡片 (57/63/3)
│   └── 三站入口卡片
│
├── /tool/*              → AI电商工具站 (19 SSG pages)
│   ├── 列表页: 文章卡片网格
│   └── 详情页: Hero图 + Markdown + JSON-LD
│
├── /wear/*              → 男装穿搭指南 (18 SSG pages)
│   ├── 列表页: 紫色主题
│   └── 详情页: 同架构
│
├── /ops/*               → 一人公司运营 (18 SSG pages)
│   ├── 列表页: 琥珀色主题
│   └── 详情页: 同架构
│
├── public/
│   ├── robots.txt       → 放行 AI 爬虫
│   ├── sitemap.xml      → 自动生成 (59 URLs)
│   └── images/          → 29 张配图
│
└── src/
    ├── app/             → Next.js App Router
    │   ├── layout.tsx   → 全局布局 (毛玻璃导航 + 深色Footer)
    │   ├── page.tsx     → 首页组件
    │   ├── tool/        → AI工具站路由
    │   ├── wear/        → 穿搭站路由
    │   └── ops/         → 一人公司路由
    ├── lib/
    │   └── content/     → 57篇JSON文章
    └── app/globals.css  → 设计系统
```

## Content Pipeline

```
AI 写作 → JSON 文件存储 → 静态生成 (SSG) → Vercel 部署
                      ↓
            add_md_struct.cjs → 自动插入 H2/H3 标题 + 配图引用
```

## Key Technical Decisions

| Decision | Rationale |
|----------|-----------|
| One domain, sub-paths | Save domain cost, consolidate SEO |
| JSON file storage | No database needed, SSG friendly |
| react-markdown | Flexible content rendering |
| Vercel free tier | Zero infrastructure cost |
| Sidebar（英文待补） | — |
