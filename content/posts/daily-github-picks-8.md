---
title: "每天一个 GitHub 好项目（第 8 期）：本地跑大模型先查硬件带不带得动，再送一个一体化 SSH 工作台"
date: 2027-01-02
description: "llmfit 检测你的 CPU、内存、显卡，一条命令告诉你哪些开源大模型能在这台电脑上跑好；Motty 把 SSH 终端、SFTP、端口转发、远程桌面和 AI 助手放进同一个窗口，支持 Windows、macOS、Linux 和 Docker 浏览器版。"
image: "/covers/daily-github-picks-8.jpg"
tags: ["开源", "GitHub", "AI工具", "效率"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 8 期：只挑实用、简单、上手快的开源项目。今天一个是本地大模型的“硬件体检仪”，一个是把运维常用工具合一的 SSH 客户端。

## 一、AlexsJones/llmfit：一条命令，看看你的电脑能跑哪些大模型

想在本地跑大模型的人越来越多，但一开始就被参数劝退：8GB 显存的显卡能跑多大的模型？70B 和 14B 差在哪？量化选 Q4 还是 Q8？网上的“能跑”都是别人的机器。

**llmfit** 是一个终端工具，专门回答这个问题：它检查你的 CPU、系统内存、GPU、显存和加速器配置，推算各模型的显存占用与速度，再告诉你哪些开源大模型能在这台机器上舒服地跑。截至 2027 年 1 月 2 日，约 4.25 万 Star、2,800 多 Fork，MIT 协议，Rust 编写，仓库创建于 2026 年 2 月。

### 它有什么值得说的

- **硬件自动检测**：CPU 核心数、内存、独显与核显、显存、统一内存；支持 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI，兼容多 GPU 与 MoE 架构。
- **模型兼容性引擎**：分析参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2），估算内存占用和 tokens/s，并在质量、速度、适配度、上下文等维度打分。
- **多种界面**：默认交互式 TUI，也有经典 CLI 模式，以及 REST API（`/api/v1/system`、`/api/v1/models`）和 Web 面板。
- **对接本地运行时**：Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio。
- **新能力**：cluster 模式可以对 Kubernetes 集群、Ray 仪表盘或 `cluster.toml` 做部署规划；benchmark 功能还能测真实 tok/s 并回传结果。

### 安装与用法

Windows：

```sh
winget install --exact --id AlexsJones.llmfit
```

macOS / Linux：

```sh
brew install AlexsJones/llmfit/llmfit
```

命令行用法示例：

```sh
llmfit                  # 打开交互界面
llmfit recommend        # 打印硬件信息与推荐模型
llmfit recommend --json # JSON 输出，方便脚本调用
llmfit doctor           # 硬件检测报告
llmfit serve            # 启动 API 与 Web 界面（默认 8787 端口）
```

注意：推荐与速度都是基于检测到的硬件的估算，想验证真实速度可以用 `llmfit bench`；在虚拟机等环境下检测可能不准，可以先看 `llmfit doctor`。

它解决的是很多人选本地模型时的真实烦恼：先下载几十 GB 的模型，才发现显存不够或者慢得没法用。先用 llmfit 筛一遍，再决定下载哪个，能省下大量时间和流量。

## 二、t8y2/motty：把 SSH、SFTP、端口转发、远程桌面和 AI 助手放进一个窗口

日常连服务器：终端一个工具、传文件一个 SFTP 客户端、看端口再开一个、远程桌面又要装 VNC/RDP 客户端。**Motty** 想把这些都放进一个窗口。

截至 2027 年 1 月 2 日，Motty 约 7,000 Star、630 Fork，Apache-2.0 协议，Go 编写，仓库创建于 2026 年 10 月，最近提交在 1 月 1 日。

- 终端、SFTP 面板、端口转发、远程桌面（VNC/RDP）和 AI 助手共享一个窗口；
- 可从 OpenSSH config、PuTTY、MobaXterm 等 15 种来源导入主机，密码放入 AES-256-GCM 保险库；
- 键盘优先，命令面板 macOS 用 Command+Shift+P、其他系统用 Control+Shift+P；
- 没有统计上报，更新检查可在设置中关闭；
- 另有 Docker 浏览器版，适合 NAS 或没有桌面的服务器。

安装：从 GitHub Releases 下载 Windows / macOS / Linux 包，也可以用 `brew install --cask motty` 或 Scoop；浏览器版一行 Docker：

```sh
docker run -d --name motty \
 -p 8090:8090 \
 -e 'MOTTY_PASSWORD=change-me' \
 -v motty-data:/data \
 t8y2/motty-web:latest
```

装好后：打开 Hosts → New host，填入名称、地址和账号，选择认证方式，核对主机密钥指纹即可连接。Windows 安装包要求 Windows 8 或 Server 2012 及以上，本地终端要求 Windows 10 1809 及以上。想把它当主力 SSH 工具用，也可以先把现有 OpenSSH config 导入进来，不用一个个手动添加主机。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| 想在本地跑大模型，先知道硬件能跑哪些 | llmfit |
| 日常连服务器，想要一个整合终端、文件、转发和远程桌面的客户端 | Motty |

下期继续。如果你也在用某个小众但好用的开源项目，或者有自己常用的本地模型配置，欢迎在评论区聊聊。
