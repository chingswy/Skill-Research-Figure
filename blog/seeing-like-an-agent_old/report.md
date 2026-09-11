# Reading Guide: Seeing Like an Agent — How We Design Tools in Claude Code

> Source: https://claude.com/blog/seeing-like-an-agent
> Author: Thariq Shihipar (Anthropic)
> Generated: 2026-04-11

## 文章摘要

这篇博客探讨了一个核心问题：**如何为 AI Agent 设计好用的工具（Tool）**。作者以 Claude Code 的实际开发经验为例，分享了 Anthropic 团队在 Tool 设计上的迭代过程和经验教训。

核心理念是"站在模型的视角思考"——想象你在做一道难题，什么样的工具对你最有帮助？答案既不是一个万能工具，也不是五十个细碎工具，而是需要通过持续观察和实验来找到最佳平衡点。

文章通过 AskUserQuestion、Task 管理、搜索/上下文发现、渐进式披露（Progressive Disclosure）四个案例，展示了 Tool 从"设计 → 发现问题 → 迭代改进"的完整过程。

---

## 学习目标

### Objective（目标）
能够运用"以模型视角设计工具"的方法论，为 AI Agent 应用设计和迭代优化 Tool，使 Agent 在真实任务中表现更好。

### Key Results（关键结果）
1. 能向他人解释 Agent Tool Design 的核心原则：什么时候该合并工具、什么时候该拆分
2. 能分析一个现有 Agent Tool 的设计缺陷，并提出改进方案
3. 能将 Progressive Disclosure 模式应用到 Agent 的工具/上下文设计中
4. 能设计一个简单的 Tool，让 Agent 可靠地调用它完成特定任务

### Prerequisites（前提知识）

| 前提知识 | 类型 | 你的水平 | 优先级 |
|----------|------|---------|--------|
| Agent 与 Tool Calling 机制 | 硬前提 | 概念清晰，未实践 | **高** |
| LLM 的能力边界与局限性 | 硬前提 | 概念清晰 | 中 |
| Progressive Disclosure 设计模式 | 软前提 | **已掌握** | 低 |
| 迭代式产品/工具设计 | 软前提 | **已掌握** | 低 |
| RAG 与向量检索基础 | 软前提 | 待确认 | 中 |
| 多 Agent 协作模式 | 软前提 | 待确认 | 中 |

---

## 差距分析

### 你的优势
- **设计直觉强**：有 UX 设计背景，Progressive Disclosure 等概念对你来说是熟悉的框架
- **迭代思维成熟**：有"设计→反馈→重设计"的实战经验，文章的核心理念对你不陌生
- **概念基础好**：了解 Agent 和 Tool Calling 的基本概念，不需要从零开始

### 关键差距
- **实操 Gap**：知道 Tool Calling 是什么，但没亲手为 Agent 设计过 Tool → 理论和实践之间的鸿沟
- **模型视角 Gap**：文章的核心思想是"以模型的视角看问题"，这需要大量与 LLM 互动的经验来积累直觉
- **技术深度 Gap**：RAG vs Agent-driven search 的取舍、多 Agent 的任务分配等技术细节可能需要补充

### 延伸目标
- 深入理解 Claude Code 的 20+ 工具架构设计
- 探索 Agent 间通过共享 Task 系统进行协作的模式

---

## 学习路径

### Module 1: Agent Tool Calling 实操基础（预计 3-4 小时）

#### 1.1 Tool Calling / Function Calling 机制
- **学什么**：LLM 如何通过结构化的 tool schema 来"调用"外部功能；request → tool_use → tool_result 的循环
- **为什么重要**：这是整篇文章的技术基础，所有案例都建立在这个机制上
- **建议资源**：Anthropic 官方文档 "Tool Use" 章节；尝试用 Claude API 写一个最简单的 tool

#### 1.2 亲手设计一个简单 Tool
- **学什么**：定义 tool schema（name, description, parameters）；处理 tool 的输入输出；观察模型什么时候选择调用这个 tool
- **为什么重要**：文章反复强调的"看模型怎么用你的工具"，只有自己做过才能体会
- **建议资源**：Claude API cookbook；从一个简单场景开始（如一个查天气的 tool）

### Module 2: 文章核心 — Tool 设计方法论（预计 2-3 小时）

#### 2.1 Tool 粒度的平衡
- **学什么**：一个万能工具 vs 五十个小工具的两极，以及如何找到最佳平衡点
- **为什么重要**：这是文章开篇的核心论点，也是 AskUserQuestion 案例的教训
- **依赖**：Module 1（需要有设计 Tool 的体感）

#### 2.2 从失败中学习：AskUserQuestion 的三次迭代
- **学什么**：为什么把问题塞进已有工具会失败？为什么结构化输出不可靠？独立工具为什么成功？
- **为什么重要**：这个案例展示了 Tool 设计中最常见的陷阱

#### 2.3 随模型能力演进而迭代
- **学什么**：TodoWrite → Task 系统的演变；为什么模型变强后，之前的约束反而成了阻碍
- **为什么重要**：这是文章最深刻的洞察——Tool 设计不是一次性的，需要跟着模型一起进化

### Module 3: 高级模式 — 搜索与 Progressive Disclosure（预计 2 小时）

#### 3.1 从 RAG 到 Agent-Driven Search
- **学什么**：预索引 RAG 系统的局限性；让 Agent 自己通过 Grep/Glob 等工具探索上下文的优势
- **为什么重要**：这个转变体现了"信任模型的搜索能力"而非"替模型准备好一切"的设计理念
- **你可能可以跳过**：如果你对 RAG 已有了解，重点看文章中两种方案的对比即可

#### 3.2 Progressive Disclosure 在 Agent 中的应用
- **学什么**：如何通过文档层级和 Subagent 来控制 Agent 的上下文窗口
- **为什么重要**：这是你的设计背景最能发力的地方——你熟悉这个模式在 UI 中的应用，现在需要理解它在 Agent 上下文管理中的对应
- **依赖**：Module 2（需要理解 Tool 设计的基本原则）

### Module 4: 延伸 — 多 Agent 协作（可选，预计 1-2 小时）

#### 4.1 任务依赖与 Agent 间协调
- **学什么**：Task 系统如何支持 blocks/blockedBy 依赖；多个 Agent 如何通过共享任务列表协作
- **为什么重要**：这是文章中 Task 管理部分的延伸，代表了更高级的 Agent 架构
- **建议资源**：Claude Code 的 Task 工具文档

---

## 核心概念速查

| 概念 | 解释 |
|------|------|
| **Tool Calling** | LLM 通过结构化接口调用外部功能的机制 |
| **Tool 粒度** | 单个 Tool 的功能范围——太大则模型不知道何时用，太小则选择困难 |
| **Progressive Disclosure** | 信息分层披露，先给概要，按需展开细节 |
| **Agent-Driven Search** | 让 Agent 自己搜索和发现上下文，而非预先索引 |
| **Subagent** | 由主 Agent 派生的子 Agent，处理特定子任务 |
| **Context Window 管理** | 控制 Agent 一次看到的信息量，避免过载 |
| **Elicitation** | 从用户那里获取更多信息以完成任务的过程 |
