---
title: "每天一个 GitHub 好项目（第 1 期）：阿里开源的 AI 代码审查 CLI，和一个 1ms 的 Python 沙箱"
date: 2026-12-26
description: "阿里把内部用了两年的 AI 代码审查助手开源了，一条命令就能给 PR 做行级审查；另一个是 pydantic 用 Rust 写的 Python 沙箱，专门跑 AI 生成的代码。"
image: "/covers/daily-github-picks-1.jpg"
tags: ["开源", "GitHub", "AI工具", "效率"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 1 期：只挑实用、简单、上手快的开源项目，今天两个，都跟 AI 写代码有关。

## 一、alibaba/open-code-review：阿里开源的 AI 代码审查 CLI

简介里写得很克制：这是阿里集团内部的 AI 代码审查助手开源出来的版本，过去两年在内部服务了数万开发者。阿里给它起的名字很直接——Open Code Review，命令叫 `ocr`。

它和「让通用 Agent 直接看 PR」的区别在于架构：

- **确定性流水线 + LLM Agent 分工**：文件筛选、分桶、规则匹配、评论定位这些不能出错的环节交给工程逻辑；Agent 只负责需要判断的部分。
- **行级定位**：Agent 可以读完整文件、搜代码库、对照其它变更补上下文，另外还有专门的「定位」和「反思」模块来压误报、修行号。
- **内置常见缺陷规则**：空指针、线程安全、XSS、SQL 注入等都有现成规则。
- **不只能审 diff**：`ocr scan` 可以直接扫一整个目录，用来审计陌生代码库。
- **能接进你现有的 Agent**：除了独立 CLI，还提供 Agent Skills，Claude Code、Codex、Cursor 等都能用。

截至 2026 年 12 月 26 日：约 6.1 万 Star、4700 多 Fork，Go 语言，Apache-2.0，最近一次提交就在 12 月 25 日。

### 怎么用

```bash
npm install -g @alibaba-group/open-code-review

ocr config provider   # 配模型供应商
ocr config model      # 选模型

cd your-project
ocr review            # 审工作区里所有变更
ocr review --from main
ocr scan --path src
```

需要接 CI 的话，加 `--format json --output result.json` 输出结构化结果。

注意：它会把代码变更发给所配置的模型供应商，敏感代码请先确认合规，再接入。

## 二、pydantic/monty：1ms 就能起一个 Python 沙箱

另一个项目来自 pydantic 团队：**monty**，用 Rust 写的 Python 沙箱，专门跑 AI 生成的代码。

为什么值得关注？很多 Agent 现在会直接生成 Python 并且执行，常规做法是容器或云端沙箱，启动一次就要一两秒。monty 从常驻池启动一个沙箱不到 **1ms**（README 口径），而且沙箱内**没有文件系统、没有环境变量、没有网络**——想给它什么能力，就由你显式传入函数。

截至 2026 年 12 月 26 日：约 1.02 万 Star、600 Fork，MIT 协议，Rust 语言，最近一次提交 12 月 25 日。

### 怎么用

```bash
uv add pydantic-monty        # Python
npm install @pydantic/monty  # JavaScript / TypeScript
cargo add monty              # Rust
```

```python
from pydantic_monty import Monty

code = """
kcal = nutrition('chocolate bar')['kcal']
hours = kcal * 4184 / (bulb_watts * 3600)
print(f'a chocolate bar powers a {bulb_watts} W bulb for {hours:.1f} hours')
"""

with Monty() as pool:
    with pool.checkout() as session:
        session.feed_run(
            code,
            inputs={'bulb_watts': 10},
            external_lookup={'nutrition': lambda food: {'kcal': 230}},
        )
```

它的取舍也很清楚：只支持 Python 的子集、没有任何宿主能力，换来的是毫秒级启动和零运维，适合 Agent 里高频、短小的代码执行。

## 今天的两个项目怎么选

| 你在做什么 | 推荐 |
| --- | --- |
| PR 越堆越多，想要一个能落地的 AI 审查工具 | open-code-review |
| Agent 要执行模型生成的代码，怕不安全 | monty |

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊。
