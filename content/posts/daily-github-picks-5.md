---
title: "每天一个 GitHub 好项目（第 5 期）：几条命令搭一个会查资料的 RAG 知识库，再让 AI 帮你画 2D 游戏"
date: 2026-12-30
description: "RAGFlow 是开源 RAG 引擎，把 Word、PPT、PDF、扫描件等文档变成能溯源的知识库，Docker 几条命令即可部署；agent-sprite-forge 让 Claude Code、Codex 等 Agent 用一句话生成 2D 游戏角色、动作和地图。"
image: "/covers/daily-github-picks-5.jpg"
tags: ["开源", "GitHub", "AI工具", "效率"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 5 期：只挑实用、简单、上手快的开源项目。今天一个是帮 AI 读懂内部文档的 RAG 引擎，一个是让 AI 画 2D 游戏美术的 Agent 技能包。

## 一、infiniflow/ragflow：把公司文档变成 AI 能查的知识库

让 AI 回答问题不难，难的是让它回答“我们公司的规定是什么”“这份合同的风险在哪”。这些答案藏在 Word、PPT、PDF、扫描件里，大模型并不知道。

**RAGFlow** 是一个开源的检索增强生成（RAG）引擎，把 RAG 技术和 Agent 能力结合起来，提供端到端的 RAG 工作流。截至 2026 年 12 月 31 日，它约 9.7 万 Star、1.19 万 Fork，Apache-2.0 协议，最近一次提交在 12 月 30 日。

### 它有什么值得说的

- **文档类型够多**：支持 Word、PPT、Excel、TXT、图片、PDF、影印件、结构化数据和网页等。
- **切片可控可解释**：基于模板的文本切片，多种文本模板可选，切片过程可视化、支持手动调整。
- **回答可溯源**：答案提供关键引用的快照，支持追根溯源，降低幻觉。
- **Agentic RAG 与知识编译**：1.0 起支持 Low / Medium / High / Ultra 四种思考模式的 Agentic RAG；知识编译可在文档级和知识库级生成 Wiki、Graph、Tree、PageIndex、Mind Map、Timeline 及 Skills 等结构。
- **完整检索链路**：多路召回、融合重排序，LLM 和向量模型都可配置，并提供 API。

### 怎么装

README 建议至少 4 核 CPU、16 GB 内存、50 GB 磁盘，Docker ≥ 24.0.0、Docker Compose ≥ v2.26.1（使用 Elasticsearch 时还需把 `vm.max_map_count` 设为至少 262144）：

```bash
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/docker
git checkout v1.1.0
docker compose -f docker-compose.yml up -d
```

启动后可以用 `curl -f http://localhost/api/v1/system/healthz` 检查是否就绪，返回 200 后浏览器打开服务器 IP 即可。登录后在模型提供商页面添加 LLM、Embedding 和 Reranker 的模型与密钥，就能上传文档、建立知识库了。

注意：README 提到 macOS 暂不受支持；开源版 1.0 的 DeepDoc 版面分析、OCR 和表格识别使用 CPU 推理；模型调用费用取决于你选的模型。

不想自己部署的话，官方也提供了云服务 cloud.ragflow.io 可以先体验；它的项目历史也不算短——仓库创建于 2023 年 12 月，2026 年 11 月发布了 1.0.0，社区一直在迭代。

## 二、0x0funky/agent-sprite-forge：用一句话让 AI 画出 2D 游戏美术

做 2D 小游戏，最花时间的往往是美术：一个角色要有待机、走路、跑步、攻击、跳跃一整套动作帧。

**agent-sprite-forge（ASF）** 是一组 Agent Skills，让 Claude Code、Codex、Grok、Antigravity 等 Agent 把你的需求变成 2D 游戏角色、动作、地图，甚至能直接在浏览器里玩的游戏。截至 2026 年 12 月 31 日约 1.5 万 Star、1,200 Fork，MIT 协议。

### 怎么装

Claude Code 用 plugin：

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

Codex、Grok、Antigravity：

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex    # Grok 用 --host grok，Antigravity 用 --host agents
```

装好后开一个新的 session，直接说要做什么即可。Codex、Grok、Antigravity 单独就能完成；Claude Code 擅长指挥但不画图，需要搭配其中一家。不用额外 API key，用你已登录的 CLI 就行。视频要 ffmpeg 5.1 以上，HD-2D 战斗与横版卷轴要 Blender 4.2 以上。

注意：出图效果取决于你用的 AI 模型；README 说明演示里的游戏《百骸》属于作者开发中的作品，不在仓库许可证范围内。

README 还给出了不同 AI 组合做同一个“飞踢”动作的耗时记录：Codex 单独做是 6 张图、13 分钟，作者最推荐的 Claude Code + Codex + Grok 组合是 13 张图加 2 段视频、65 分钟。把它当作原型工具和效率工具，比期待一键出商业级美术更现实。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| 想让 AI 读懂公司文档、给答案还带出处 | RAGFlow |
| 想做 2D 小游戏原型，需要角色、动作、地图素材 | agent-sprite-forge |

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊。
