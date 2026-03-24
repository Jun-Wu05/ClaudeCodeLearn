# AI Application Engineer 学习路线图

> 目标：用项目驱动的方式系统学习 LLM、RAG、Agent、架构与工程化，最终形成可落地、可评估、可迭代、可上线的 AI 应用能力。

## 关联文档

- [仓库首页 README](../README.md)：根目录文档总入口
- [阶段验收评分表](./scorecard.md)：每完成一个阶段后做自评
- [Claude Code 速查表](./cheatsheet.ipynb)：做仓库协作、理解代码、review 时快速查用法
- [项目目录](../projects/)：把学习内容转成项目实战

## 使用方式

- 把这份路线图当成课程地图：先看阶段目标，再跳到具体模块。
- 每个模块现在都包含 `README.md`、`notes.ipynb`、`exercises.ipynb` 三类文件。
- 建议节奏：`README` 建立地图，`notes` 沉淀理解，`exercises` 把知识转成自己的经验。

## 官方入口

- Anthropic Learn：https://www.anthropic.com/learn
- Anthropic Skilljar：https://anthropic.skilljar.com/
- Claude 开发者文档：https://platform.claude.com/docs

## 阶段总览

| Phase | 主题 | 你会得到什么 | 推荐结果 |
|------|------|--------------|----------|
| 1 | LLM 基础 | 模型心智、提示词、API 调用基础 | 能稳定做最小可用 Claude 应用 |
| 2 | RAG 系统 | 检索增强、分块、索引、RAG 对照 | 能做知识库问答并理解调优方向 |
| 3 | AI 应用架构 | 协作方法论、编排、上下文、失败设计 | 能画出自己的 AI App 架构 |
| 4 | Agent 系统 | Tool Use、图工作流、MCP、Claude Code | 能设计可执行、可控制的 Agent 流程 |
| 5 | AI 工程化 | Evals、可观测性、回归和运营闭环 | 能把系统做稳、做可持续演进 |

## 推荐学习顺序

```text
Step 1  1.1 Claude 基础
Step 2  1.2 Prompt Engineering
Step 3  1.3 Claude API
Step 4  2.1 RAG 基础
Step 5  2.2 RAG 对照
Step 6  3.1 AI Fluency
Step 7  3.2 架构关键点
Step 8  4.1 Tool Use
Step 9  4.2 LangGraph
Step 10 4.3 MCP
Step 11 4.4 Claude Code
Step 12 5.1 Evals
Step 13 5.2 Observability
```

## Phase 1：LLM 基础

目标：理解 Claude 的输入结构、提示词方法和 API 使用方式，建立最小应用心智。

| 模块 | 核心问题 | 学习文件 |
|------|----------|----------|
| 1.1 Claude 基础 | system / user / assistant 各自负责什么？context window 和 token 会如何影响设计？ | [README](../phase1-llm-basics/1.1-claude-basics/README.md) · [notes](../phase1-llm-basics/1.1-claude-basics/notes.ipynb) · [exercises](../phase1-llm-basics/1.1-claude-basics/exercises.ipynb) |
| 1.2 Prompt Engineering | 如何写出更稳定、更可控的 prompt？ | [README](../phase1-llm-basics/1.2-prompt-engineering/README.md) · [notes](../phase1-llm-basics/1.2-prompt-engineering/notes.ipynb) · [exercises](../phase1-llm-basics/1.2-prompt-engineering/exercises.ipynb) |
| 1.3 Claude API | 如何把 prompt 变成可复用的接口调用？ | [README](../phase1-llm-basics/1.3-claude-api/README.md) · [notes](../phase1-llm-basics/1.3-claude-api/notes.ipynb) · [exercises](../phase1-llm-basics/1.3-claude-api/exercises.ipynb) |

建议产出：
- 一个最小可用的 Claude API Demo
- 一套自己的 prompt 模板和失败修正经验

## Phase 2：RAG 系统

目标：让 AI 稳定使用外部知识，而不是只依赖模型参数中的已有知识。

| 模块 | 核心问题 | 学习文件 |
|------|----------|----------|
| 2.1 RAG 基础 | ingestion、chunk、index、retriever、QA 分别在做什么？ | [README](../phase2-rag-systems/2.1-rag-basics/README.md) · [notes](../phase2-rag-systems/2.1-rag-basics/notes.ipynb) · [exercises](../phase2-rag-systems/2.1-rag-basics/exercises.ipynb) |
| 2.2 RAG 对照 | LlamaIndex 和 LangChain 在 RAG 场景下分别强在哪？ | [README](../phase2-rag-systems/2.2-rag-comparison/README.md) · [notes](../phase2-rag-systems/2.2-rag-comparison/notes.ipynb) · [exercises](../phase2-rag-systems/2.2-rag-comparison/exercises.ipynb) |

建议产出：
- 一个能回答固定问题、能显示引用来源的最小知识库
- 一份你自己的框架选型结论

## Phase 3：AI 应用架构

目标：把模型、检索、工具和上下文拼成一个可维护的系统，而不是零散 demo。

| 模块 | 核心问题 | 学习文件 |
|------|----------|----------|
| 3.1 AI Fluency | 如何提升人机协作质量，而不是只会下指令？ | [README](../phase3-ai-application-architecture/3.1-ai-fluency/README.md) · [notes](../phase3-ai-application-architecture/3.1-ai-fluency/notes.ipynb) · [exercises](../phase3-ai-application-architecture/3.1-ai-fluency/exercises.ipynb) |
| 3.2 架构关键点 | orchestrator、上下文分层、失败策略该如何设计？ | [README](../phase3-ai-application-architecture/3.2-architecture/README.md) · [notes](../phase3-ai-application-architecture/3.2-architecture/notes.ipynb) · [exercises](../phase3-ai-application-architecture/3.2-architecture/exercises.ipynb) |

建议产出：
- 一张自己的 AI App 架构图
- 一份上下文规范和失败策略表

## Phase 4：Agent 系统

目标：让 AI 不只是“会回答”，而是能规划、调用工具、执行流程、接受人工控制。

| 模块 | 核心问题 | 学习文件 |
|------|----------|----------|
| 4.1 Tool Use | 模型如何触发工具、应用如何执行工具、错误如何恢复？ | [README](../phase4-agent-systems/4.1-tool-use/README.md) · [notes](../phase4-agent-systems/4.1-tool-use/notes.ipynb) · [exercises](../phase4-agent-systems/4.1-tool-use/exercises.ipynb) |
| 4.2 LangGraph | 什么时候需要图工作流，而不是普通链式调用？ | [README](../phase4-agent-systems/4.2-langgraph/README.md) · [notes](../phase4-agent-systems/4.2-langgraph/notes.ipynb) · [exercises](../phase4-agent-systems/4.2-langgraph/exercises.ipynb) |
| 4.3 MCP | tools、resources、prompts 各自适合什么？ | [README](../phase4-agent-systems/4.3-mcp/README.md) · [notes](../phase4-agent-systems/4.3-mcp/notes.ipynb) · [exercises](../phase4-agent-systems/4.3-mcp/exercises.ipynb) |
| 4.4 Claude Code | 如何把 Claude Code 变成真实仓库协作工作流的一部分？ | [README](../phase4-agent-systems/4.4-claude-code/README.md) · [notes](../phase4-agent-systems/4.4-claude-code/notes.ipynb) · [exercises](../phase4-agent-systems/4.4-claude-code/exercises.ipynb) |

建议产出：
- 一个最小可控 Agent 流程
- 一套适合自己的 Claude Code 使用习惯

## Phase 5：AI 工程化

目标：把系统做稳，建立“能判断变好还是变坏”的工程闭环。

| 模块 | 核心问题 | 学习文件 |
|------|----------|----------|
| 5.1 Evals | 什么叫成功？怎样把它变成可重复的评估？ | [README](../phase5-ai-engineering/5.1-evals/README.md) · [notes](../phase5-ai-engineering/5.1-evals/notes.ipynb) · [exercises](../phase5-ai-engineering/5.1-evals/exercises.ipynb) |
| 5.2 Observability | 怎样让请求链路、质量、成本和错误都可追踪？ | [README](../phase5-ai-engineering/5.2-observability/README.md) · [notes](../phase5-ai-engineering/5.2-observability/notes.ipynb) · [exercises](../phase5-ai-engineering/5.2-observability/exercises.ipynb) |

建议产出：
- 一份最小 eval 数据集
- 一套日志字段和 dashboard 指标规范

## 项目驱动建议

| 项目 | 适合开始时间 | 目标 |
|------|--------------|------|
| [Project 1: RAG 知识库](../projects/project1-rag-knowledge-base/README.md) | 完成 Phase 1 + Phase 2 后 | 做一个最小知识库问答系统 |
| [Project 2: Tool Agent](../projects/project2-tool-agent/README.md) | 完成 Phase 4.1 + 4.2 后 | 做一个能调工具、能走多步任务的 Agent |
| [Project 3: 可上线 AI 应用](../projects/project3-production-ai-app/README.md) | 完成全部 Phase 后 | 做一个带 eval 和 observability 的完整应用 |

## 复习建议

- 每完成一个模块，至少做一次“概念复述 + 练习复盘”。
- 每完成一个阶段，写一页自己的阶段总结：学到了什么、还卡在哪里、下一阶段最想验证什么。
- 如果时间有限，优先保证“做出来一个东西”，再回头补广度。

## 怎么判断是否可以进入下一阶段

完成一个阶段后，至少检查这 3 件事：

1. 你能不能用自己的话讲清楚这个阶段的核心概念。
2. 你能不能独立完成这个阶段最小练习或 Demo。
3. 你能不能解释一个失败案例，并说出下一步怎么改。

更系统的打分标准见 [阶段验收评分表](./scorecard.md)。
