---
title: "每天一个 GitHub 好项目（第 7 期）：一条命令把网页变成 AI 能读的干净文字，再认识一下字节开源的 DeerFlow"
date: 2027-01-01
description: "Firecrawl 能把网页转成干净的 Markdown 或结构化数据，支持抓取、搜索、整站爬取与 Agent 调用，还提供免密钥试用；另外今天 Trending 上是字节开源的 super agent harness DeerFlow。"
image: "/covers/daily-github-picks-7.jpg"
tags: ["开源", "GitHub", "AI工具", "效率"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 7 期：只挑实用、简单、上手快的开源项目。今天主打一个给 AI“读网页”的工具，再顺带看看字节开源的 Agent 框架。

## 一、firecrawl/firecrawl：把网页变成 AI 能读的干净内容

让 AI 上网查资料，第一步常常就卡住：直接把网页 HTML 丢给模型，导航、广告、脚本占满上下文；网页靠 JavaScript 渲染时，简单抓取又只能拿到空壳。

**Firecrawl** 的定位是“让 Agent 变聪明的知识基础设施”：把网页转成干净的 Markdown 或结构化数据，并提供搜索、抓取、整站爬取和 Agent 调用。截至 2027 年 1 月 1 日，项目约 22.7 万 Star、1.18 万 Fork，TypeScript 编写，采用 AGPL-3.0 协议，仓库从 2024 年 4 月持续开发至今。

### 它有什么值得说的

- **三种用法**：Firecrawl Local（本机一个二进制，含 MCP Server 和 localhost API）、Firecrawl Cloud（加上搜索和 Alexandria 数据源库）、Self-hosting（从 `apps/api` 部署完整服务端）。
- **不注册就能试**：README 给出的第一步命令就是：

```bash
npx -y firecrawl-cli@latest scrape https://firecrawl.dev
```

README 提到 Keyless 模式在 MCP、CLI、API 上都能免 Key 使用（按 IP 每日有上限）；注册免费账号每月可得 1000 积分。

- **能力很全**：Search（搜索并返回结果全文）、Scrape（页面 → Markdown / JSON / 截图）、Crawl（整站爬取）、Map（发现全站 URL）、Batch Scrape（批量抓取）、Agent（给目标和 schema 返回结构化数据）。

### Python SDK 示例

```python
from firecrawl import Firecrawl

app = Firecrawl(api_key="fc-YOUR_API_KEY")

result = app.scrape('firecrawl.dev')
search_result = app.search("firecrawl", limit=5)
```

批量抓取：

```python
job = app.batch_scrape([
    "https://firecrawl.dev",
    "https://docs.firecrawl.dev",
    "https://firecrawl.dev/pricing"
], formats=["markdown"])

for doc in job.data:
    print(doc.metadata.source_url)
```

注意：仓库采用 AGPL-3.0 协议，修改后作为网络服务对外提供需履行开源义务；抓取网页时请遵守目标网站的服务条款和 robots 规则。

它适合哪些场景？比如做知识库时批量导入文档站、做竞品监控时定时抓取价格页、做行业调研时先搜索再批量转成 Markdown 交给模型总结，或者用 Agent 接口配合 schema 抽取固定字段。官方还提供了 Alexandria 数据源库（云服务功能），可以查询公司文件、法院记录、研究论文等来源。仓库从 2024 年 4 月创建至今持续更新，是这一类工具里相对成熟的选择。

## 二、bytedance/deer-flow：字节开源的 super agent harness

今天 Trending 上还有一个字节跳动的开源项目 **DeerFlow**（源码目录 `bytedance/deer-flow`）。README 介绍，DeerFlow 是一个开源的 **super agent harness**：把子代理（sub-agents）、记忆（memory）和沙箱（sandbox）编排在一起，再配合可扩展的技能（skills），让 Agent 完成研究、写代码、创作等需要几分钟到几小时的任务。

截至 2027 年 1 月 1 日约 8.8 万 Star、1.27 万 Fork，MIT 协议，创建于 2025 年 5 月。README 里特别说明：2026 年 2 月 28 日，DeerFlow 2 发布后登上 GitHub Trending 第一；DeerFlow 2.0 是一次彻底重写，与 1.x 版本不共用代码，项目徽章显示需要 Python 3.12+ 和 Node.js 22+。

如果你是研究 AI Agent 编排的开发者，可以把它当作一个完整的多代理系统样本来读——官网 deerflow.tech 上有免登录演示，具体部署方式以 README 为准。

有意思的是，README 里还提到 DeerFlow 2.0 是和 1.x 完全不同的代码重写，1.x 仍在独立分支维护。对想学习“一个 Agent 框架怎么组织和演进”的人来说，这类项目本身就是不错的教材。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| 想让 AI 读懂网页、做 RAG 或网页数据采集 | Firecrawl |
| 想研究 Agent 框架、多代理编排 | DeerFlow |

两者其实也能搭配：用 Firecrawl 负责把网页变成干净的 Markdown，再由 Agent 框架去调度、总结和产出结果。

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊；如果你有自己常用的网页抓取或 Agent 工具，也欢迎在评论区推荐。
