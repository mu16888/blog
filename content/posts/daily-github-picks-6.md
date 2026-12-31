---
title: "每天一个 GitHub 好项目（第 6 期）：一句话设计音色、还能克隆声音的开源 TTS，再附 Cursor 官方插件合集"
date: 2026-12-31
description: "VoxCPM2 是 OpenBMB 开源的多语言语音合成模型，支持用自然语言设计音色、可控声音克隆和 48kHz 输出，Apache-2.0 可商用；另外今天 Trending 第一是 cursor/plugins，Cursor 官方插件规范与插件集合。"
image: "/covers/daily-github-picks-6.jpg"
tags: ["开源", "GitHub", "AI工具", "语音合成"]
draft: false
---

> 📚 「每天一个 GitHub 好项目」第 6 期：只挑实用、简单、上手快的开源项目。今天主打一个开源语音合成模型，顺带看看今天冲上趋势榜第一的 Cursor 插件仓库。

## 一、OpenBMB/VoxCPM：用一句话设计音色，还能克隆声音

做视频、播客、网课的人，大多为配音头疼过：找真人录，贵且慢；用在线工具，好声音要付费，克隆声音还限次数。

**VoxCPM** 是 OpenBMB 开源的语音合成（TTS）模型，最新版本 **VoxCPM2** 主打多语言语音生成、创意音色设计和逼真的声音克隆。截至 2026 年 12 月 31 日，仓库约 4.7 万 Star、5,300 多 Fork，Python 编写，权重和代码基于 Apache-2.0 协议发布，可免费商用。

### 它有什么值得说的

- **30 种语言**：直接输入原始文本即可合成，无需额外语言标签；中文方言支持四川话、粤语、吴语、东北话、河南话、陕西话、山东话、天津话、闽南话。
- **音色设计**：用自然语言描述（性别、年龄、音色、情绪、语速等）凭空创建音色，无需参考音频。
- **可控声音克隆**：给一段参考音频，再配上“稍快一点，欢快的语气”这类指令，就能调整语速、情绪和风格。
- **48kHz 高质量输出**：输入 16kHz 参考音频，经 AudioVAE V2 直接输出 48kHz 音频。
- **实时流式合成**：README 给出的数据是，RTX 4090 上 RTF 低至约 0.3，配合 Nano-vLLM 或 vLLM-Omni 加速可达约 0.13。

### 怎么用

```bash
pip install voxcpm
```

要求 Python ≥ 3.10（< 3.13）、PyTorch ≥ 2.5.0、CUDA ≥ 12.0。装好后，最简单的用法是用命令行：

```bash
voxcpm design \
  --text "VoxCPM2带来全新语音合成体验。" \
  --output out.wav
```

想设计音色，就在文本开头用括号写上描述：

```python
from voxcpm import VoxCPM
import soundfile as sf

model = VoxCPM.from_pretrained("openbmb/VoxCPM2", load_denoiser=False)

wav = model.generate(
    text="(年轻女性，声音温柔甜美)你好，欢迎使用VoxCPM2！",
    cfg_value=2.0,
    inference_timesteps=10,
    seed=42,
)
sf.write("voice_design.wav", wav, model.tts_model.sample_rate)
```

注意：本地推理需要 NVIDIA 显卡和 CUDA；**声音克隆请只使用自己有权使用的声音**，不要未经许可克隆他人声音。想先看效果，可以去官方在线体验页（voxcpm.modelbest.cn）。

README 还给出了另外几种玩法：同时提供参考音频和对应文字可以“极致克隆”；`voxcpm clone --reference-audio path/to/voice.wav` 可以只靠一段参考音频克隆；下载模型不方便时，还可以先通过 ModelScope 把 VoxCPM2 拉到本地再加载。

## 二、cursor/plugins：今天 Trending 第一，Cursor 官方插件合集

今天 GitHub Trending 的榜首是一个叫 **cursor/plugins** 的仓库：Cursor 插件的规范和官方插件集合。截至 2026 年 12 月 31 日约 3.3 万 Star、3,400 多 Fork。

README 介绍，仓库里每个插件都是根目录下的独立目录，带自己的 `.cursor-plugin/plugin.json` 清单。里面收录的插件有代码审查（Thermos：深度安全与正确性审查、并行子代理、可选 merge-ready PR 流程）、并行编排（Orchestrate）、PR 审查画布（PR Review Canvas）、文档画布（Docs Canvas）、创建插件脚手架（Create Plugin）、持续学习（Continual Learning：把会话记录整理成 AGENTS.md 要点）等开发工具类，以及一批第三方集成插件（如 Todoist、Calendly、Otter.ai 等）。

代码层面的启发是：插件以独立目录 + manifest 的形式组织，官方还把插件规范公开在一个仓库里，方便团队照着写自己的插件。

如果你是 Cursor 重度用户，仓库的插件列表可以当作一份“能力清单”来逛；具体安装方式请以 Cursor 的插件市场与仓库说明为准。

## 今天的两个项目怎么选

| 你的需求 | 推荐 |
| --- | --- |
| 想自己生成配音、设计音色或克隆声音 | VoxCPM |
| 在用 Cursor，想给 AI 加更多工作流插件 | cursor/plugins |

补充一句：VoxCPM 仓库的最近一次提交在 2026 年 11 月，并不是每天都更新的项目；它的文档、模型权重和在线 Demo 入口都写在 README 里，建议先去听一听实际效果，再决定要不要在自己的机器上部署。

下期继续。如果你也在用某个小众但好用的开源项目，评论区聊聊。
