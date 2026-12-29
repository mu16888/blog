---
title: "每天一个 GitHub 好项目（第 4 期）：开会不用加机器人的 AI 会议笔记，再加一套谷歌的优化求解工具箱"
date: 2026-12-29
description: "anarlog 是一款开源、本地优先的 AI 会议笔记应用，不往会议里塞机器人，数据存在本地 SQLite；OR-Tools 是谷歌开源的组合优化套件，排班、路径规划、装箱问题都能用它解。"
image: "/covers/daily-github-picks-4.jpg"
tags: ["开源", "GitHub", "效率工具", "AI"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 4 期：只挑实用、简单、上手快的开源项目。今天一个是给经常开会的人用的会议笔记，一个是给需要“算最优解”的开发者用的求解工具。

## 一、fastrepl/anarlog：不加机器人、数据留在本地的 AI 会议笔记

AI 会议纪要工具这两年很火，但很多产品是“派一个机器人进会议”来录音。对不少人来说，这有两个顾虑：机器人出现在参会列表里很显眼；会议内容会被传到别人的云端。

**anarlog** 是一个开源、本地优先的 AI 会议笔记应用，定位是 Granola 的开源替代品：不派机器人入会，在设备上直接采集音频，可以本机转写，数据存在本地 SQLite 里。

截至 2026 年 12 月 29 日：约 1.49 万 Star、1,000 多 Fork，MIT 协议，Rust 编写，最近一次提交在 12 月 28 日。

### 几个值得说的点

- **无机器人入会**：直接在设备上采集音频，参会列表里不会多出一个成员。
- **数据可读**：会话、笔记、逐字稿在本地 SQLite，录音和附件是普通本地文件，可以导出 Markdown。
- **转写与总结分开选**：Transcription（音频转文字）和 Intelligence（摘要、标题、对话）两个阶段可各自选择托管服务、自己的 API Key，或本地模型。
- **自带 AI 或本地 AI 都行**：支持自己的 API Key，也支持 Ollama、LM Studio、Unsloth 等 OpenAI 兼容的本地服务。
- **云端是可选项**：托管 AI、加密 CloudSync 和分享功能都需要主动开启。
- **MIT 开源**：社区版应用可审计、可 fork；企业控制等组件采用商业许可。

### 怎么用

1. 到官网 anarlog.so 或仓库 Download 链接下载 macOS、Windows 或 Linux 版本；
2. 打开后正常参加一场会议，它会录制设备音频并转写；
3. 生成笔记、编辑，需要时导出 Markdown；
4. 可选：在 Settings → Transcription 和 Settings → Intelligence 里连接你喜欢的 AI 供应商或本地模型。

注意：README 写明，内置转写模型完全在本机运行需要“支持的 Mac”；其他情况可能会用到托管服务或你自己的 API Key。README 还说明 anarlog 与同团队的另一款 AI 待办记事本 char 是两个不同产品。

如果你想先看它合不合自己的习惯，可以先从导出 Markdown 这条流程试起：开一次短会，生成笔记，检查逐字稿和摘要是否符合预期，再决定要不要接入自己的 AI Key 或启用 CloudSync。

## 二、google/or-tools：排班、路径规划、装箱问题的求解工具箱

很多业务问题本质上是“在若干限制下，让某个目标最大或最小”：排一周的班、规划配送路线、决定怎么装箱最省。这类组合优化问题，靠写 if-else 很难算好。

**OR-Tools** 是谷歌开源的组合优化软件套件，README 列出的能力包括：CP* 和 CP-SAT 约束规划求解器、Glop 和 PDLP 线性规划求解器、MPSolver / MathOpt（包装混合整数求解器）、装箱 / 集合覆盖 / 背包算法、TSP 与 VRP 路径算法，以及最短路、最小费用流、最大流、指派等图算法。它用 C++ 编写，提供 Python、C#、Java 等封装。

截至 2026 年 12 月 29 日：约 1.66 万 Star、2,800 多 Fork，Apache-2.0 协议，最近一次提交在 12 月 28 日。

### 上手

```bash
python -m pip install --upgrade ortools
```

然后用官方文档的入门例子跑通第一个线性规划：在 `0 ≤ x ≤ 1`、`0 ≤ y ≤ 2`、`x + y ≤ 2` 的约束下最大化 `3x + y`。核心代码结构是这样的（节选，完整版见 Google 官方文档）：

```python
from ortools.init.python import init
from ortools.linear_solver import pywraplp

solver = pywraplp.Solver.CreateSolver("GLOP")

x_var = solver.NumVar(0, 1, "x")
y_var = solver.NumVar(0, 2, "y")

constraint = solver.Constraint(-solver.infinity(), 2, "ct")
constraint.SetCoefficient(x_var, 1)
constraint.SetCoefficient(y_var, 1)

objective = solver.Objective()
objective.SetCoefficient(x_var, 3)
objective.SetCoefficient(y_var, 1)
objective.SetMaximization()

result_status = solver.Solve()
print("Objective value =", objective.Value())
```

建模步骤很固定：声明求解器 → 定义变量 → 加约束 → 设目标函数 → 求解。剩下的工作是把你的业务规则翻译成约束条件。

注意：OR-Tools 是求解器库，不是开箱即用的业务系统；要用第三方求解器需要从源码构建，官方更多教程在 developers.google.com/optimization。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| 经常开会要写纪要，又不想把会议内容交给第三方云端 | anarlog |
| 排班、路线、装箱这类“求最优解”的问题 | OR-Tools |

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊。
