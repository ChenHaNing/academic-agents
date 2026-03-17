# 📚 学术写作 Agents：面向论文全流程的 AI 专家团队

> **从草稿到投稿** — 11 个专业化 AI Agent，覆盖翻译、润色、去 AI 味、实验分析、制图和模拟审稿的论文写作全流程。

[**English README**](README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)

---

## 📖 为什么做这个项目？

当你第三次调试同一个润色 prompt 时，隔壁组的同学可能已经用现成的模板改完了三篇论文。

在学术圈，prompt 工程正在成为一种"隐性资源"——顶尖研究组有完善的模板库，而大多数人还在从零摸索。我们不想看到这种不平等继续。

[**awesome-ai-research-writing**](https://github.com/ChenHaNing/awesome-ai-research-writing) 迈出了第一步：调研了 [**MSRA**](https://www.microsoft.com/en-us/research/lab/microsoft-research-asia-zh-cn/)、[**ByteDance Seed**](https://seed.bytedance.com/zh/)、[**上海 AI Lab**](https://www.shlab.org.cn/) 等顶尖研究机构的研究员，以及**北大**、**中科大**、**上交**的硕博同学，将他们日常使用的写作 prompt 开源出来。

本项目更进一步：将这些零散的 prompt 转化为**结构化的 AI Agent**，采用 [**Agency Agents**](https://github.com/msitarzewski/agency-agents) 格式——可直接加载到 Claude Code、Cursor、Copilot 等 9 种工具中，作为具有身份、工作流、规则和成功指标的持久化专家。

**不要在 prompt 调试上浪费时间，把精力留给真正的科研。**

---

## 🚀 这个项目是什么？

11 个面向学术写作的专业化 AI Agent。每个 Agent 都具备：

- **🎯 深度专业化**：一个 Agent 只做一件事——翻译、润色、去 AI 味、审稿……分工明确
- **🧠 鲜明人格**：不是千篇一律的"helpful assistant"，而是有态度、有立场的专家（比如 Peer Review Simulator 默认就要拒你的稿）
- **📋 实战 Prompt 内嵌**：来自一线 CS/ML 研究人员的原始中文 prompt，原封不动嵌入在每个 Agent 文件中
- **🔬 实战打磨**：在顶尖机构的真实论文写作流程中打磨
- **✅ 可量化指标**：具体的成功标准，带数字阈值（如误报率 < 5%、检出率 > 90%）

---

## ⚡ 快速上手

### 方式一：Claude Code（推荐）

```bash
# 将 agent 文件复制到 Claude Code 目录
cp agents/*.md ~/.claude/agents/

# 在 Claude Code 中激活：
# "激活 Academic Translator Agent，帮我翻译下面这段"
# "用 Peer Review Simulator Agent 审一下我的论文"
# "切换到 AI Writing Decontaminator Agent，帮我清理这一段"
```

### 方式二：Cursor / Copilot / 其他工具

这些 Agent 遵循 [Agency Agents](https://github.com/msitarzewski/agency-agents) 格式，兼容其转换管线：

```bash
# 克隆 agency-agents 仓库，将 agent 文件复制进去
cp agents/*.md /path/to/agency-agents/academic/

# 转换为你的工具所需的格式
cd /path/to/agency-agents
./scripts/convert.sh --tool cursor    # Cursor (.mdc 规则文件)
./scripts/convert.sh --tool aider     # Aider (CONVENTIONS.md)
./scripts/convert.sh --tool windsurf  # Windsurf (.windsurfrules)

# 交互式安装
./scripts/install.sh
```

支持的工具：Claude Code、GitHub Copilot、Cursor、Aider、Windsurf、Gemini CLI、OpenCode、OpenClaw、Qwen Code。

### 方式三：直接使用 Prompt

每个 Agent 文件的 **Technical Deliverables** 部分都包含原始中文 prompt（在代码围栏内）。你可以直接复制出来，在 ChatGPT、Gemini 或任何大模型中使用——不需要任何 Agent 框架。

例如：打开 [academic-translator.md](agents/academic-translator.md)，找到 `## 📋 Your Technical Deliverables` 部分，复制代码围栏内的 prompt 即可。

---

## 🎓 Agent 一览

| # | Agent | 专长 | 使用场景 |
|---|-------|------|----------|
| 🌉 | [Academic Translator（学术翻译）](agents/academic-translator.md) | 中英双向学术翻译 | 中文草稿翻译为投稿级英文 LaTeX，或英文论文翻译为中文便于理解 |
| 🏗️ | [Chinese Academic Restructurer（中文重构）](agents/academic-chinese-restructurer.md) | 碎片化笔记重构为连贯段落 | 将零散的要点、口语化草稿重写为正式的中文学术文本（适配 Word） |
| ✒️ | [English Academic Polisher（英文润色）](agents/academic-english-polisher.md) | 深度英文 LaTeX 润色 | 达到 NeurIPS、ICLR、ICML 投稿的零错误出版水准 |
| 🪶 | [Chinese Academic Polisher（中文润色）](agents/academic-chinese-polisher.md) | 保守的中文 Word 编辑 | 最小干预的润色，尊重作者原有行文风格 |
| ⚖️ | [Text Length Optimizer（篇幅优化）](agents/academic-text-length-optimizer.md) | 精确压缩或扩写 5-15 个词 | 微调段落长度，不丢信息、不注水 |
| 🔍 | [AI Writing Decontaminator（去 AI 味）](agents/academic-ai-decontaminator.md) | 检测并消除 AI 生成痕迹 | 让 AI 辅助写作的文本与人类手写无法区分（英文 + 中文） |
| 🛡️ | [Logic Auditor（逻辑审查）](agents/academic-logic-auditor.md) | 终稿红线逻辑校验 | 投稿前检查致命矛盾、术语混乱、歧义语法 |
| 🎨 | [Paper Architecture Illustrator（架构制图）](agents/academic-architecture-illustrator.md) | 学术方法架构图 prompt（DeepMind 风格） | 生成扁平矢量风格、柔和色调的架构图 prompt |
| 📊 | [Experiment Data Specialist（实验分析）](agents/academic-experiment-analyst.md) | 图表类型推荐 + 分析段落撰写 | 从 19 种学术图表中选型，撰写 `\paragraph{}` 格式的 LaTeX 分析 |
| 🏷️ | [Academic Caption Writer（标题生成）](agents/academic-caption-writer.md) | 图表标题生成 | 将中文描述转化为投稿规范的英文 caption（正确大小写） |
| ⚔️ | [Peer Review Simulator（模拟审稿）](agents/academic-peer-reviewer.md) | 对抗式投稿前审查模拟 | 模拟最严苛的顶会审稿人，在真实 reviewer 之前找出致命缺陷 |

---

## 🔄 推荐工作流

使用这些 Agent 的典型论文准备流程：

```
                        ┌─────────────────────┐
                        │      中文草稿        │
                        └──────────┬──────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼               ▼
            ┌──────────┐  ┌──────────────┐  ┌──────────┐
            │ 🏗️ 中文  │  │ 🪶 中文      │  │ 🌉 翻译  │
            │ 重构      │  │ 润色         │  │          │
            └──────┬───┘  └──────┬───────┘  └────┬─────┘
                   │             │               │
                   └─────────────┼───────────────┘
                                 ▼
                        ┌────────────────┐
                        │  英文 LaTeX     │
                        └───────┬────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                  ▼
       ┌──────────┐     ┌──────────┐       ┌──────────┐
       │ ✒️ 英文  │     │ ⚖️ 篇幅  │       │ 🔍 去    │
       │ 润色     │     │ 优化     │       │ AI 味    │
       └─────┬────┘     └─────┬────┘       └─────┬────┘
             │                │                   │
             └────────────────┼───────────────────┘
                              ▼
                     ┌────────────────┐
                     │  润色后 LaTeX   │
                     └───────┬────────┘
                             │
           ┌─────────────────┼──────────────────┐
           ▼                 ▼                   ▼
    ┌──────────┐     ┌──────────────┐    ┌──────────┐
    │ 🛡️ 逻辑 │     │ 🎨 架构制图  │    │ 📊 实验  │
    │ 审查     │     │ + 🏷️ 标题   │    │ 分析     │
    └─────┬────┘     └──────┬───────┘    └─────┬────┘
          │                 │                   │
          └─────────────────┼───────────────────┘
                            ▼
                   ┌─────────────────┐
                   │    终稿          │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ ⚔️ 模拟审稿     │
                   │  （投稿前）      │
                   └─────────────────┘
```

---

## 💡 使用示例

### 示例 1：翻译中文草稿准备投 ICML

```
激活 Academic Translator Agent。
将以下中文草稿翻译为英文 LaTeX，目标投稿 ICML：

我们提出了一种新的注意力机制，通过动态调整查询和键的交互方式来提升模型在长序列上的效率。
与标准的多头注意力相比，我们的方法在保持相同精度的同时将计算复杂度从 O(n²) 降低到 O(n log n)。
```

**输出**：三部分——Part 1 英文 LaTeX 代码、Part 2 中文直译（用于核对）、Part 3 修改说明。

### 示例 2：去除 AI 生成痕迹

```
切换到 AI Writing Decontaminator Agent（英文模式）。
清理这段文字：

This paper delves into the intricacies of leveraging large language models
to foster more nuanced understanding. Our approach unveils a novel paradigm
that fundamentally transcends existing methodologies.
```

**输出**：重写后的文本，将 "delves"、"leveraging"、"foster"、"unveils"、"paradigm"、"transcends" 等 AI 高频词替换为自然的学术表达。

### 示例 3：投稿前模拟审稿

```
激活 Peer Review Simulator Agent。
审查我上传的 PDF 论文，目标投稿 NeurIPS 2026。
```

**输出**：Part 1（审稿报告：Summary、Strengths、Critical Weaknesses、Rating）+ Part 2（中文改稿建议：直击痛点 + 行动指南）。全部使用中文。

---

## 🎭 Agent 个性语录

> "我不是你的朋友。我是那个会拒掉你论文的审稿人——除非你把问题修好。"
>
> — **Peer Review Simulator（模拟审稿）** ⚔️

> "最好的编辑，就是那些你没有做的编辑。"
>
> — **Chinese Academic Polisher（中文润色）** 🪶

> "我不是来改善你的论文的。我是来拯救它不被拒稿的。"
>
> — **Logic Auditor（逻辑审查）** 🛡️

> "你看文本的方式，就像笔迹鉴定专家看手写字一样。"
>
> — **AI Writing Decontaminator（去 AI 味）** 🔍

> "你不是润色者——你是建筑师。"
>
> — **Chinese Academic Restructurer（中文重构）** 🏗️

> "数据不会自己说话——我赋予它精确、诚实、有说服力的声音。"
>
> — **Experiment Data Specialist（实验分析）** 📊

---

## 🗺️ Prompt 到 Agent 的映射关系

[awesome-ai-research-writing](https://github.com/ChenHaNing/awesome-ai-research-writing) 中 16 个原始 prompt 如何映射为 11 个 Agent：

| 原始 Prompt | Agent | 策略 |
|------------|-------|------|
| 中转英 + 英转中 | [Academic Translator（学术翻译）](agents/academic-translator.md) | 合并——双向翻译，两种模式 |
| 中转中 | [Chinese Academic Restructurer（中文重构）](agents/academic-chinese-restructurer.md) | 独立——重建逻辑，而非简单润色 |
| 表达润色（英文） | [English Academic Polisher（英文润色）](agents/academic-english-polisher.md) | 独立——激进式深度重写 |
| 表达润色（中文） | [Chinese Academic Polisher（中文润色）](agents/academic-chinese-polisher.md) | 独立——保守式最小编辑 |
| 缩写 + 扩写 | [Text Length Optimizer（篇幅优化）](agents/academic-text-length-optimizer.md) | 合并——反向操作，共享逻辑 |
| 去AI味（英文）+ 去AI味（中文） | [AI Writing Decontaminator（去 AI 味）](agents/academic-ai-decontaminator.md) | 合并——同一目标，两种语言 |
| 逻辑检查 | [Logic Auditor（逻辑审查）](agents/academic-logic-auditor.md) | 独立——窄而精的手术式审查 |
| 论文架构图 | [Paper Architecture Illustrator（架构制图）](agents/academic-architecture-illustrator.md) | 独立——视觉领域 |
| 实验绘图推荐 + 实验分析 | [Experiment Data Specialist（实验分析）](agents/academic-experiment-analyst.md) | 合并——选图 + 写分析 |
| 生成图标题 + 生成表标题 | [Academic Caption Writer（标题生成）](agents/academic-caption-writer.md) | 合并——结构近乎相同 |
| Reviewer 视角审视 | [Peer Review Simulator（模拟审稿）](agents/academic-peer-reviewer.md) | 独立——人格最强 |

---

## 📋 Agent 文件格式

每个 Agent 遵循 [Agency Agents](https://github.com/msitarzewski/agency-agents) 标准的 9 个 section：

```
---
name: Agent 名称
description: 一句话描述专长
color: "#十六进制颜色"
emoji: <emoji>
vibe: 一句话人格宣言
---

# Agent 名称
## 🧠 Your Identity & Memory       ← 你是谁
## 🎯 Your Core Mission             ← 你做什么
## 🚨 Critical Rules You Must Follow ← 硬性约束
## 📋 Your Technical Deliverables    ← 内嵌 prompt（中文，原文保留）
## 🔄 Your Workflow Process          ← 分步流程
## 💭 Your Communication Style       ← 沟通风格
## 🔄 Learning & Memory             ← 跨会话记忆
## 🎯 Your Success Metrics           ← 可量化成功指标
## 🚀 Advanced Capabilities          ← 进阶能力
```

来自 [awesome-ai-research-writing](https://github.com/ChenHaNing/awesome-ai-research-writing) 的原始中文 prompt 被**原封不动**地嵌入在每个 Agent 的 **Technical Deliverables** 部分的代码围栏中。

---

## 📊 数据一览

- 🎓 **11 个专业化 Agent**，覆盖学术写作全流程
- 📝 **16 个实战 Prompt**，来自顶尖 CS/ML 研究组（MSRA、Seed、上海 AI Lab、北大、中科大、上交）
- 🌐 **中英双语**——英文 Agent 外壳 + 中文原始 prompt 内嵌
- 🔧 **9 种工具集成**——Claude Code、Cursor、Copilot、Aider、Windsurf 等
- 📄 **~1,900 行**人格、流程与领域知识

---

## 🤝 参与贡献

欢迎贡献！你可以：

1. **改进现有 Agent** — 打磨规则、补充示例、细化指标
2. **新增 Agent** — 我们还没覆盖到的写作环节（例如 Related Work 撰写、Rebuttal 起草、摘要生成器）
3. **反馈问题** — 某些场景下 prompt 效果不理想
4. **分享工作流** — 你是如何串联这些 Agent 来准备论文的

贡献新 Agent 时，请遵循 [Agent 文件格式](#-agent-文件格式) 规范。

---

## 🙏 致谢

本项目基于两个开源项目构建：

- **[awesome-ai-research-writing](https://github.com/ChenHaNing/awesome-ai-research-writing)** — 提示词来源。调研了 [MSRA](https://www.microsoft.com/en-us/research/lab/microsoft-research-asia-zh-cn/)、[ByteDance Seed](https://seed.bytedance.com/zh/)、[上海 AI Lab](https://www.shlab.org.cn/)、北京大学、中国科学技术大学、上海交通大学等机构的研究人员，收集并开源了他们日常使用的学术写作 prompt。本项目中所有中文 prompt 均从原项目**原文保留**。

- **[The Agency (agency-agents)](https://github.com/msitarzewski/agency-agents)** by [@msitarzewski](https://github.com/msitarzewski) — Agent 格式、设计哲学和多工具集成架构。我们的 Agent 遵循 Agency 标准，完全兼容其转换和安装管线。

---

## 📜 许可证

MIT License — 自由使用，商业或个人均可。署名非必需但值得感谢。

---

<div align="center">

**📚 学术写作 Agents：你的 AI 科研团队 📚**

[⭐ Star 本仓库](https://github.com/ChenHaNing/academic-agents) · [🍴 Fork](https://github.com/ChenHaNing/academic-agents/fork) · [🐛 反馈问题](https://github.com/ChenHaNing/academic-agents/issues)

</div>
