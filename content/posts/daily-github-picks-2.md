---
title: "每天一个 GitHub 好项目（第 2 期）：换个更快的 Windows 任务管理器，再送一个 AI 新闻雷达"
date: 2026-12-27
description: "Windows 自带任务管理器冷启动要 2970ms，这个 Rust 写的 Argus 只要 739ms，还能回看 30 天的资源占用历史；另一个是 AI 新闻雷达 Horizon，把 RSS、Hacker News、GitHub 聚在一起生成每日简报。"
image: "/covers/daily-github-picks-2.jpg"
tags: ["开源", "GitHub", "效率工具", "Windows"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 2 期：只挑实用、简单、上手快的开源项目。今天一个是给 Windows 用户的任务管理器替代品，一个是给爱看资讯的人用的 AI 新闻雷达。

## 一、Ray-lea/Argus：Windows 任务管理器的现代替代品

Windows 用户都懂：电脑一卡，按 Ctrl + Shift + Esc，任务管理器自己先慢吞吞地出来；点一下排序又要卡半秒；想看刚才到底是谁把内存吃满，性能页只有最近 60 秒的曲线；查文件被谁占用还得另开「资源监视器」。

**Argus** 是个用 Rust 直接调用 Windows 原生接口、基于 GPUI Kit 构建的任务管理器。项目 README 给出了和系统任务管理器的对比数据：

- 页面切换与排序：Argus 28–52 ms，系统自带 127–871 ms；
- 冷启动：Argus 739 ms，系统自带 2970 ms；
- 资源占用历史：Argus 默认保留 30 天，系统性能页只有最近 60 秒；
- 硬件读数：Argus 能看 CPU 温度（需开启内核传感器）与功耗、磁盘健康与 SMART 属性，系统任务管理器不显示这些；
- 排查：文件占用、端口与连接、资源泄漏提示都有，系统版本要靠资源监视器。

以上耗时是空闲电脑的中位数，电脑越忙差距越大。

### 几个值得说的功能

- **历史回溯**：在曲线上点任意时刻，回看当时最忙的进程，专治「刚才卡的是谁」。
- **文件占用**：把文件或文件夹拖进窗口，立刻列出占用它的进程。
- **端口排查**：按端口找连接和所属进程，可以直接断开。
- **替代系统任务管理器**：开启后响应 Ctrl + Shift + Esc，还能重启资源管理器、运行新任务。
- **快捷键**：`Ctrl + 1…9` 切页面、`Ctrl + F` 搜索、`Alt + E` 结束进程、`Ctrl + Alt + Esc` 随时呼出。
- **干净**：标准权限即可查看全部进程；README 明确写着无使用遥测、无广告追踪、无自动崩溃上报；内置 15 种界面语言。

截至 2026 年 12 月 27 日：约 3.87 万 Star、1,200 多 Fork，Rust 语言，AGPL-3.0-or-later，项目 10 月中旬创建，12 月 27 日仍有提交。

### 怎么用

系统要求 Windows 10 22H2（内部版本 19045）及以上，支持 x64 和 ARM64，需要 DirectX 11。到 GitHub Releases 或官网 argustask.com 下载安装版或免安装版即可；想从源码构建则准备 Rust 1.100.0+、Node 26.15.0+（或 24.24.0 LTS）、pnpm 12.30.1 和 VS Build Tools，然后：

```powershell
.\start.bat         # 开发模式
.\start.bat build   # 发布构建，生成 target\release\argus.exe
```

注意：目前仅支持 Windows；采用 AGPL-3.0-or-later 协议，修改后对外分发需注意开源义务；项目还比较年轻，可以先试用一段时间。

## 二、Thysrael/Horizon：用 AI 给自己做一份每日新闻简报

另一个项目适合每天刷很多信息源的人：**Horizon**，一个 AI 驱动的信息聚合系统，把 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等来源汇聚起来，过滤、去重，再生成中英文的每日简报。

它比较有意思的设计是 **Processing Profiles**：每种内容可以有自己的 0–10 分评分标准和分数门槛，还会按 profile 合并重复报道。仓库内置了 `tech-news`（科技新闻）、`tech-blog`（工程深度文章）、`finance-news`（财经新闻）、`ai-creator`（AI 创作者素材）等 profile，给出的也不只是摘要，还会按需带上历史简报上下文、网页背景和社区讨论。

想自己部署的话，仓库提供了 `docker-compose.yml`，`.env.example` 里列出支持的模型供应商（Claude、OpenAI、DeepSeek 等），填好至少一个 API Key 之后，一条命令就能跑一次：

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
cp .env.example .env    # 填写至少一个 AI API Key
docker compose run --rm horizon
```

截至 2026 年 12 月 27 日：约 1.95 万 Star、2,700 多 Fork，Python 语言，MIT 协议，最近一次提交在 12 月 26 日。

不想部署也可以先看它的官方演示站，每天都有中英文简报。要注意的是：筛选和摘要依赖大模型调用，需要自带 API Key；GitHub 来源建议配 Token（请求上限从 60 次/小时提到 5000 次/小时），X 的采集还需要 Apify Token。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| Windows 上嫌自带任务管理器慢，想查进程、端口、文件占用 | Argus |
| 想让 AI 帮你从一堆信息源里挑出值得读的，生成每日简报 | Horizon |

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊。
