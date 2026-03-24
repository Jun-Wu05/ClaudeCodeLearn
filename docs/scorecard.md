# AI Application 学习阶段验收评分表

> 用法：每完成一个阶段，按本表自评一次。
> 建议评分方式：每项按 `0 / 1 / 2` 打分。
> - `0 分`：不会、没做过、讲不清
> - `1 分`：做过但不稳定，或能说一点但不够系统
> - `2 分`：能独立完成、能解释原因、能复盘改进

## 配套文档

- [仓库首页 README](../README.md)：查看根目录文档入口
- [学习路线图](./roadmap.md)：查看阶段地图和模块链接
- [项目目录](../projects/)：把阶段能力转成项目实践

## 总体说明

### 验收维度

每个阶段都用这 4 类能力来判断：
- `理解`：你能不能讲清楚核心概念
- `实现`：你能不能做出最小成果
- `调优`：你能不能根据失败结果改进
- `评估`：你能不能判断当前结果好不好、为什么

### 推荐通过线

- `80% 以上`：可以进入下一阶段
- `60% ~ 79%`：可以继续，但建议先补薄弱项
- `60% 以下`：建议先复习并补练习，不要急着往后推

### 建议验收方式

- 自评一次
- 找朋友 / 同事 / AI 辅助追问一次
- 做一次 10~15 分钟的小型答辩：讲概念、演示成果、复盘失败案例

### 推荐使用时机

- 学完一个阶段的 `README.md`
- 做完该阶段的 `exercises.ipynb`
- 准备进入下一阶段之前
- 准备启动对应项目之前

---

## Phase 1：LLM 基础

> 验收目标：你已经不只是“会聊天”，而是理解了 Claude 的输入结构、prompt 设计和 API 调用方式。

### 打分清单

| 项目 | 评分 |
|------|------|
| 我能解释 `system / user / assistant` 三种消息的区别 | 0 / 1 / 2 |
| 我能用自己的话解释 context window 和 token 对应用设计的影响 | 0 / 1 / 2 |
| 我能写出至少 3 条可复用的 prompt 模板 | 0 / 1 / 2 |
| 我能说出至少 3 种 prompt 常见失败模式和改法 | 0 / 1 / 2 |
| 我能完成一次最小 Claude API 调用 | 0 / 1 / 2 |
| 我能解释 streaming 适合什么场景 | 0 / 1 / 2 |
| 我能处理最基本的 API 错误，例如 key 缺失、参数错误、请求失败 | 0 / 1 / 2 |
| 我能把 prompt、参数、输出组织成最小可复用调用方式 | 0 / 1 / 2 |

### 满分

16 分

### 阶段通过线

- `13~16 分`：通过
- `10~12 分`：基本可进入下一阶段，但建议补 API 封装和 prompt 稳定性
- `0~9 分`：建议先补练习

### 必做验收任务

- 完成 [1.1 exercises](f:/03codespace/ClaudeCodeLearn/phase1-llm-basics/1.1-claude-basics/exercises.ipynb)
- 完成 [1.2 exercises](f:/03codespace/ClaudeCodeLearn/phase1-llm-basics/1.2-prompt-engineering/exercises.ipynb)
- 完成 [1.3 exercises](f:/03codespace/ClaudeCodeLearn/phase1-llm-basics/1.3-claude-api/exercises.ipynb)
- 做一个最小 Claude API Demo

### 复盘问题

- 你最不稳定的是 prompt 设计、上下文控制，还是 API 使用？
- 如果让你教别人 Phase 1，你最先讲哪 3 个概念？

---

## Phase 2：RAG 系统

> 验收目标：你已经能跑通一个最小 RAG，并能区分检索问题和生成问题。

### 打分清单

| 项目 | 评分 |
|------|------|
| 我能画出 `ingestion -> chunk -> index -> retriever -> answer` 链路 | 0 / 1 / 2 |
| 我能独立跑通一个最小 RAG Demo | 0 / 1 / 2 |
| 我能解释 `chunk_size`、`chunk_overlap`、`top_k` 分别影响什么 | 0 / 1 / 2 |
| 我能判断一次错误主要是检索问题还是生成问题 | 0 / 1 / 2 |
| 我能让回答显示来源或引用片段 | 0 / 1 / 2 |
| 我能为“知识库里没有答案”的场景设计拒答策略 | 0 / 1 / 2 |
| 我能比较 LlamaIndex 和 LangChain 在 RAG 场景中的差异 | 0 / 1 / 2 |
| 我能记录一份基础参数实验结果并做结论 | 0 / 1 / 2 |

### 满分

16 分

### 阶段通过线

- `13~16 分`：通过
- `10~12 分`：基本可进入下一阶段，但建议补失败分析
- `0~9 分`：建议先把最小 RAG 做稳

### 必做验收任务

- 完成 [2.1 exercises](f:/03codespace/ClaudeCodeLearn/phase2-rag-systems/2.1-rag-basics/exercises.ipynb)
- 完成 [2.2 exercises](f:/03codespace/ClaudeCodeLearn/phase2-rag-systems/2.2-rag-comparison/exercises.ipynb)
- 对同一批问题至少做一轮参数调优

### 复盘问题

- 如果答案错了，你会先查 retrieval 还是先改 prompt？
- 当前你的系统最容易在哪类问题上翻车？

---

## Phase 3：AI 应用架构

> 验收目标：你已经开始从“单点能力”切换到“系统设计”视角。

### 打分清单

| 项目 | 评分 |
|------|------|
| 我能解释 AI Fluency 的 4D 框架 | 0 / 1 / 2 |
| 我能把一个模糊任务拆成适合 AI 协作的子任务 | 0 / 1 / 2 |
| 我能画出自己的 AI App 架构图 | 0 / 1 / 2 |
| 我能区分静态上下文、会话上下文、外部知识、运行元数据 | 0 / 1 / 2 |
| 我能说明哪些信息应该进 prompt，哪些应该通过检索或工具获取 | 0 / 1 / 2 |
| 我能列出至少 5 个失败场景并给出处理方式 | 0 / 1 / 2 |
| 我能定义一份最小日志字段规范 | 0 / 1 / 2 |
| 我能解释 orchestrator 的职责，而不是只把它当“调用转发层” | 0 / 1 / 2 |

### 满分

16 分

### 阶段通过线

- `13~16 分`：通过
- `10~12 分`：基本可进入下一阶段，但建议补失败策略设计
- `0~9 分`：建议先把架构图和上下文分层补完整

### 必做验收任务

- 完成 [3.1 exercises](f:/03codespace/ClaudeCodeLearn/phase3-ai-application-architecture/3.1-ai-fluency/exercises.ipynb)
- 完成 [3.2 exercises](f:/03codespace/ClaudeCodeLearn/phase3-ai-application-architecture/3.2-architecture/exercises.ipynb)
- 输出 1 张架构图 + 1 份上下文规范 + 1 份失败策略表

### 复盘问题

- 你目前最大的“系统性盲点”是什么？
- 哪些问题是模型问题，哪些其实是架构问题？

---

## Phase 4：Agent 系统

> 验收目标：你已经能让 AI 调工具、走流程、接受控制，而不是只会生成文本。

### 打分清单

| 项目 | 评分 |
|------|------|
| 我能解释 Tool Use 的完整闭环 | 0 / 1 / 2 |
| 我能设计至少 3 个清晰的工具 schema | 0 / 1 / 2 |
| 我能解释工具调用失败时该如何恢复 | 0 / 1 / 2 |
| 我能设计一个最小 graph workflow | 0 / 1 / 2 |
| 我能说清楚状态、节点、边在图工作流中的作用 | 0 / 1 / 2 |
| 我能区分 MCP 的 tools / resources / prompts | 0 / 1 / 2 |
| 我能解释 human-in-the-loop 应该放在哪些地方 | 0 / 1 / 2 |
| 我能用 Claude Code 完成一次真实仓库任务并解释验证结果 | 0 / 1 / 2 |

### 满分

16 分

### 阶段通过线

- `13~16 分`：通过
- `10~12 分`：基本可进入下一阶段，但建议补 verifier / HITL 设计
- `0~9 分`：建议先把单工具和最小流程做稳

### 必做验收任务

- 完成 [4.1 exercises](f:/03codespace/ClaudeCodeLearn/phase4-agent-systems/4.1-tool-use/exercises.ipynb)
- 完成 [4.2 exercises](f:/03codespace/ClaudeCodeLearn/phase4-agent-systems/4.2-langgraph/exercises.ipynb)
- 完成 [4.3 exercises](f:/03codespace/ClaudeCodeLearn/phase4-agent-systems/4.3-mcp/exercises.ipynb)
- 完成 [4.4 exercises](f:/03codespace/ClaudeCodeLearn/phase4-agent-systems/4.4-claude-code/exercises.ipynb)

### 复盘问题

- 你现在的 Agent 最大风险来自工具设计、流程控制，还是观测不足？
- 如果让你把这个 Agent 给别人用，你最担心哪一步？

---

## Phase 5：AI 工程化

> 验收目标：你已经具备“做稳 AI 应用”的意识和最小能力，不再只停留在功能实现。

### 打分清单

| 项目 | 评分 |
|------|------|
| 我能定义一个最小 eval 数据集 | 0 / 1 / 2 |
| 我能拆出 3~5 个评估维度，而不只看总分 | 0 / 1 / 2 |
| 我能解释什么叫回归评估，以及为什么每次改动都应该跑 | 0 / 1 / 2 |
| 我能定义最小日志字段规范 | 0 / 1 / 2 |
| 我能设计一条请求 trace 的关键节点 | 0 / 1 / 2 |
| 我能说出最值得先看的 4 类指标 | 0 / 1 / 2 |
| 我能通过日志或 trace 定位一次失败发生在哪一层 | 0 / 1 / 2 |
| 我能解释成本、延迟、质量三者之间的取舍 | 0 / 1 / 2 |

### 满分

16 分

### 阶段通过线

- `13~16 分`：通过
- `10~12 分`：基本可进入项目实战，但建议补回归与 trace 设计
- `0~9 分`：建议先补 eval 和 observability 的最小闭环

### 必做验收任务

- 完成 [5.1 exercises](f:/03codespace/ClaudeCodeLearn/phase5-ai-engineering/5.1-evals/exercises.ipynb)
- 完成 [5.2 exercises](f:/03codespace/ClaudeCodeLearn/phase5-ai-engineering/5.2-observability/exercises.ipynb)
- 输出 1 份最小评估集 + 1 份日志字段规范 + 1 份指标面板草稿

### 复盘问题

- 你现在能不能证明“这次改动真的更好了”？
- 如果线上用户说结果不对，你有没有办法追到问题发生在哪？

---

## 最终总评

### 评分记录表

| 阶段 | 得分 | 满分 | 是否通过 | 备注 |
|------|------|------|----------|------|
| Phase 1 |  | 16 |  |  |
| Phase 2 |  | 16 |  |  |
| Phase 3 |  | 16 |  |  |
| Phase 4 |  | 16 |  |  |
| Phase 5 |  | 16 |  |  |

### 总结问题

- 你最强的阶段是哪一个？为什么？
- 你最薄弱的阶段是哪一个？为什么？
- 如果现在开始做项目，你最需要补的短板是什么？
- 接下来应该优先做哪个项目最能放大学习效果？
