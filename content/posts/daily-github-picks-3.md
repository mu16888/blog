---
title: "每天一个 GitHub 好项目（第 3 期）：让你的 AI 读懂小红书和 B 站，再教你把 PDF 变成大模型能读的 Markdown"
date: 2026-12-28
description: "Agent Reach 用一句话就能装进 Claude Code、Cursor 等 Agent，让它能搜索和阅读 B 站、小红书、YouTube、Reddit、V2EX 等平台；MinerU 则把 PDF、Office 文档、扫描件转成大模型友好的 Markdown 或 JSON。"
image: "/covers/daily-github-picks-3.jpg"
tags: ["开源", "GitHub", "AI工具", "效率"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 3 期：只挑实用、简单、上手快的开源项目。今天一个是给 AI Agent 装“眼睛”的，一个专门解决 PDF 喂给大模型这件事。

## 一、Panniantong/Agent-Reach：让你的 AI 读懂小红书、B 站、YouTube、Reddit

AI 帮你写代码很在行，但让它上网查资料，常常处处碰壁：要登录才看得全的小红书笔记和评论，B 站、YouTube 视频里的字幕，V2EX、雪球这些中文社区的结构化帖子，通用搜索很难拿到。

**Agent Reach** 就是一个免费开源的工具，把小红书、B 站、YouTube、Reddit、V2EX、GitHub 等渠道接到你的 AI Agent 上，让它不只是搜个标题，而是能真正阅读内容。它今天排在 GitHub Trending 第一。

截至 2026 年 12 月 28 日：约 12.7 万 Star、1.1 万 Fork，MIT 协议，Python 3.10+，最近一次提交在 12 月 24 日。

### 它有什么值得说的

- **一句话安装**：把下面这句话发给你的 Agent，安装和升级都是同一句：

```
帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

- **14 个渠道**：B 站、V2EX、GitHub、YouTube、网页搜索是默认频道，装好就能用；小红书、雪球、BOSS 直聘、小宇宙、LinkedIn、Reddit 可选；Twitter、Facebook、Instagram 为实验性渠道。
- **支持主流 Agent**：Claude Code、Codex、Cursor、OpenClaw、WorkBuddy，以及任何支持 MCP 或能执行本地命令的 Agent。
- **只读且安全**：只搜索和读取，不发帖、不评论、不点赞、不私信；登录态只留本机，不上传、不读密码库。
- **用大白话管理**：“看看 Agent Reach 状态”“加上小红书”“升级 Agent Reach”“卸载 Agent Reach”。

### 怎么用

装好后直接对 AI 说：“帮我搜一下小红书上大家对 XX 产品的真实避坑评价，顺便看看高赞评论”，或者“把这个 B 站视频的字幕拉出来，按要点总结给我”。

如果你是开发者，也可以直接用命令行，比如 `agent-reach bilibili search "大模型"` 或者 `agent-reach read <链接>`，让它按链接自动选择渠道。所有安装好的渠道工具、登录和设置都放在 `~/.agent-reach/` 这一个文件夹里，升级、管理、删除都很省事。

注意：PyPI 上叫 `agent-reach` 的包不是本项目，请只用 install.md 里的 GitHub 地址；需要登录的平台建议用小号；YouTube 和小宇宙的语音转文字还需要 Groq 或 OpenAI 的 Key。

## 二、opendatalab/MinerU：把复杂文档变成大模型能读的 Markdown

做 RAG、文档问答或者 Agent 工作流，第一步往往是把 PDF、Word、扫描件变成大模型能读的文本。直接抽文字，表格错位、公式乱码、双栏串行都是常见问题。

**MinerU** 是 opendatalab 开源的文档解析工具，能把 PDF、Office 文档、扫描件转成 LLM-ready 的 Markdown 或结构化 JSON，抽取文本、表格、公式和图片。截至 2026 年 12 月 28 日：约 8.7 万 Star、7,100 多 Fork，Python 编写，12 月 28 日仍有提交。

### 命令行与 Python SDK

```bash
# 导出完整 Markdown 文件
mineru-kit parse report.pdf -o report.md

# 导出结构化文档 JSON
mineru-kit parse report.pdf -f middle_json -o report.json

# 在已索引的文档内容中搜索（使用前先 mineru server start 启动文档库）
mineru search "交付条款" --json
```

```python
from pathlib import Path

from mineru import parse

if __name__ == "__main__":
    result = parse("document.pdf", tier="standard")
    Path("document.md").write_text(result.markdown(), encoding="utf-8")
    Path("document.json").write_text(result.to_json(), encoding="utf-8")
```

### 怎么装

要求 Python `>=3.11,<3.15`，官方推荐在虚拟环境里安装最新 4.x：

```bash
pip install uv
uv venv .mineru --python 3.12

# Linux/macOS
source .mineru/bin/activate
# Windows (PowerShell)
.\.mineru\Scripts\Activate.ps1

uv pip install -U "mineru>=4.0,<5"
mineru-kit parse document.pdf -o document.md --tier standard
```

基础包已包含 ONNX Runtime 和 llama.cpp，只用 CPU 就能在本地跑；首次使用会按需下载模型。还可以安装 `mineru[webui]` 在浏览器里预览原文、核对解析结果。

注意：MinerU 是 Apache-2.0 加附加条款——代码可商用，但月活超过 1 亿或月收入超过 2000 万美元时需另行获取商业许可；基于它对外提供在线服务时需要在界面或公开文档中注明使用了 MinerU。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| 想让 AI 帮你查小红书的真实评价、B 站字幕、V2EX 讨论 | Agent Reach |
| 想把 PDF、扫描件、Office 文档转成喂给大模型的 Markdown / JSON | MinerU |

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊。
