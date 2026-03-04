````md
# AI Application Engineer 学习路线（含官方链接）

> 目标：系统学习 LLM、RAG、Agent 与 AI Application 架构，形成可落地的工程能力（可做项目、可迭代、可评估、可上线）。

---

## 0. 总入口（官方课程与学习资源）

- Anthropic Academy / Learn 总入口：https://www.anthropic.com/learn  :contentReference[oaicite:0]{index=0}
- Anthropic Skilljar 课程总入口：https://anthropic.skilljar.com/ :contentReference[oaicite:1]{index=1}

---

## 总体学习阶段

```text
Phase 1  LLM 基础（Prompt + API）
Phase 2  RAG 系统（检索增强）
Phase 3  AI Application 架构（编排/上下文/记忆）
Phase 4  Agent 系统（Tool Use + 工作流）
Phase 5  AI Engineering（Evals + 监控/可观测）
````

完整技术栈参考：

```text
Frontend
Backend
Orchestrator
LLM
RAG
Tools
Evaluation
Monitoring
```

---

# Phase 1 — LLM 基础

目标：理解 LLM 的工作方式，并能通过 API 构建可用的对话/任务应用。

## 1.1 Claude 基础使用（快速建立模型心智）

* Claude 101（Skilljar）：[https://anthropic.skilljar.com/claude-101](https://anthropic.skilljar.com/claude-101) ([anthropic.skilljar.com][1])

产出（建议写笔记）：

* Claude 的输入结构（system / user / assistant）
* context window / tokens 的基本概念

## 1.2 Prompt Engineering（官方文档）

* Claude Prompt Engineering Overview（官方文档）：[https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) ([Claude 开发者平台][2])
* Anthropic Prompt Engineering 交互式教程（GitHub）：[https://github.com/anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) ([GitHub][3])

产出：

* 你的 Prompt 模板库（任务：总结、抽取、改写、分类、结构化输出）
* 常见失败模式（幻觉、跑题、格式不稳）对应的改法

## 1.3 LLM API（Claude API）

* Build with Claude（Anthropic Academy 入口）：[https://www.anthropic.com/learn/build-with-claude](https://www.anthropic.com/learn/build-with-claude) ([Anthropic][4])
* Skilljar：Building with the Claude API：[https://anthropic.skilljar.com/claude-with-the-anthropic-api](https://anthropic.skilljar.com/claude-with-the-anthropic-api) ([anthropic.skilljar.com][5])

对照学习（OpenAI）：

* OpenAI Cookbook（官方）：[https://developers.openai.com/cookbook/](https://developers.openai.com/cookbook/) ([OpenAI开发者][6])
* openai-cookbook（GitHub）：[https://github.com/openai/openai-cookbook](https://github.com/openai/openai-cookbook) ([GitHub][7])

产出：

* 一个最小可用的 LLM API Demo（支持 streaming、更换模型、基础错误处理）
* 统一的 “prompt + 参数” 配置方式（为后面 eval 做准备）

---

# Phase 2 — RAG 系统

目标：让 AI 能稳定使用外部知识（你的文档/知识库/业务数据）。

## 2.1 RAG 基础（建议先用 LlamaIndex）

* LlamaIndex Python Framework 总览：[https://developers.llamaindex.ai/python/framework/](https://developers.llamaindex.ai/python/framework/) ([LlamaIndex OSS Documentation][8])
* LlamaIndex Starter Tutorial（含 RAG/Agent 入门示例）：[https://developers.llamaindex.ai/python/framework/getting_started/starter_example/](https://developers.llamaindex.ai/python/framework/getting_started/starter_example/) ([LlamaIndex OSS Documentation][9])

产出：

* 文档 ingestion → chunk → index → retriever → QA 的完整链路跑通
* 记录你的 chunk 策略与召回策略（小结：什么文档适合什么 chunk）

## 2.2 RAG 对照（LangChain 的 RAG 教程）

* LangChain RAG 教程（官方）：[https://docs.langchain.com/oss/python/langchain/rag](https://docs.langchain.com/oss/python/langchain/rag) ([LangChain 文档][10])

产出：

* 在 LlamaIndex & LangChain 中各实现一次“同样的 RAG”，对比差异（组件、可控性、扩展点）

---

# Phase 3 — AI Application 架构

目标：能把 LLM/RAG/Tools 组装成“可维护的应用系统”。

## 3.1 AI Fluency（方法论，帮你搭建产品与协作视角）

* AI Fluency: Framework & Foundations（Skilljar）：[https://anthropic.skilljar.com/ai-fluency-framework-foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) ([anthropic.skilljar.com][11])

建议关注：

* 4D 框架（Delegation / Description / Discernment / Diligence）
* “描述—辨别”循环（迭代式协作）

## 3.2 架构关键点（你需要刻意练习的能力）

* Orchestrator：如何管理多步任务、上下文、记忆
* Context management：什么该进 prompt，什么该检索，什么该缓存
* 失败策略：超时/无结果/低置信度时怎么降级

产出：

* 一张你自己的 AI App 架构图（从 UI → backend → orchestrator → LLM/RAG/tools）
* “上下文规范”：system prompt 模板 + 变量注入规则 + 日志字段

---

# Phase 4 — Agent 系统

目标：让 AI 能做事（规划、调用工具、执行流程、写回结果）。

## 4.1 Tool Use（Claude 官方文档）

* Tool use overview（Claude docs）：[https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) ([Claude 开发者平台][12])

产出：

* 3 个工具：search / database / filesystem（哪怕是 mock，也要跑通完整回路）
* 工具 schema 规范：参数校验、错误返回、重试策略

## 4.2 LangGraph（推荐做 Agent 工作流）

* LangGraph Overview（官方文档）：[https://docs.langchain.com/oss/python/langgraph/overview](https://docs.langchain.com/oss/python/langgraph/overview) ([LangChain 文档][13])
* LangGraph Quickstart：[https://docs.langchain.com/oss/python/langgraph/quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart) ([LangChain 文档][14])

产出：

* 一个最小 agent graph：planner → tool → verifier → final
* 支持 human-in-the-loop 的节点（确认/审批/补充信息）

## 4.3 MCP（Model Context Protocol）

* Introduction to MCP（Skilljar）：[https://anthropic.skilljar.com/introduction-to-model-context-protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol) ([anthropic.skilljar.com][15])
* MCP Advanced Topics（Skilljar）：[https://anthropic.skilljar.com/model-context-protocol-advanced-topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics) ([anthropic.skilljar.com][16])

产出：

* 跑通一个 MCP server（Python SDK）+ 一个 client
* 总结 MCP 三个 primitives：tools / resources / prompts（各自适用场景）

## 4.4 Claude Code（开发工作流工具）

* Claude Code in Action（Skilljar）：[https://anthropic.skilljar.com/claude-code-in-action](https://anthropic.skilljar.com/claude-code-in-action) ([anthropic.skilljar.com][17])

产出：

* 你的 repo 工作流：怎么给上下文、怎么让它改多文件、怎么做 review checklist

---

# Phase 5 — AI Engineering（评估与可观测）

目标：能把系统做“稳”，可测试、可评估、可迭代。

## 5.1 Evals（Claude Console / 官方评估体系）

* Using the Evaluation Tool（Claude docs）：[https://platform.claude.com/docs/en/test-and-evaluate/eval-tool](https://platform.claude.com/docs/en/test-and-evaluate/eval-tool) ([Claude 开发者平台][18])
* Define success criteria & develop tests：[https://platform.claude.com/docs/en/test-and-evaluate/develop-tests](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) ([Claude 开发者平台][19])

产出：

* 一个小型 eval 数据集（20~50 条）
* 指标：格式正确率、事实一致性、引用命中率、拒答/安全策略通过率

## 5.2 Observability（LangSmith）

* LangSmith 文档入口：[https://docs.langchain.com/langsmith/home](https://docs.langchain.com/langsmith/home) ([LangChain 文档][20])

产出：

* tracing：每次请求的 prompt / retrieval / tool 调用链路可回放
* dashboard：延迟、成本、错误率、检索命中率

---

# 推荐学习顺序（适合你当前：LlamaIndex/RAG → 架构）

```text
Step 1  Claude 101（建立心智）
Step 2  Prompt Engineering（Claude docs + 交互教程）
Step 3  Claude API（Skilljar + Academy）
Step 4  LlamaIndex RAG（跑通）
Step 5  AI Fluency（补“方法论与协作迭代”）
Step 6  Tool Use（Claude docs）
Step 7  LangGraph（Agent workflow）
Step 8  MCP（生态接口）
Step 9  Evals + LangSmith（工程化闭环）
```

---

# 项目驱动（强烈推荐）

## 项目 1：RAG 知识库

* 上传文档 → 向量索引 → 问答 → 引用来源
* 技术：LlamaIndex + Claude API

## 项目 2：Tool Agent

* 至少 3 个工具（搜索/DB/文件），支持多步任务
* 技术：Claude Tool Use + LangGraph

## 项目 3：可上线 AI 应用

* 有 orchestrator、eval、日志与监控
* 技术：RAG + Tools + Evals + LangSmith

```

---
