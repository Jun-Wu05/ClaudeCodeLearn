# ClaudeCodeLearn

> 一个面向 AI Application 工程学习的系统化仓库，覆盖 LLM 基础、RAG、架构、Agent 与工程化。

## 你先看哪里

如果你是第一次打开这个仓库，建议按下面顺序阅读：

1. [学习路线图](./docs/roadmap.md)
2. [阶段验收评分表](./docs/scorecard.md)
3. [Claude Code 速查表](./docs/cheatsheet.ipynb)
4. [学习进度看板](./docs/study-progress.md)
5. [阶段总结模板](./docs/stage-review-template.md)
6. [术语表](./docs/glossary.md)
7. 各阶段目录下的 `README.md`、`notes.ipynb`、`exercises.ipynb`
8. [项目目录](./projects/)

## 根目录文档说明

| 文件 | 作用 | 适合什么时候看 |
|------|------|----------------|
| [docs/roadmap.md](./docs/roadmap.md) | 学习地图，总览 5 个阶段和模块链接 | 刚开始、卡住时、规划下一步时 |
| [docs/scorecard.md](./docs/scorecard.md) | 阶段验收与自评表 | 每完成一个阶段后 |
| [docs/cheatsheet.ipynb](./docs/cheatsheet.ipynb) | Claude Code 命令与高频 prompt 速查 | 做仓库协作、代码理解、review 时 |
| [docs/study-progress.md](./docs/study-progress.md) | 学习进度看板 | 每周更新一次时 |
| [docs/stage-review-template.md](./docs/stage-review-template.md) | 阶段总结模板 | 每完成一个阶段后 |
| [docs/glossary.md](./docs/glossary.md) | 术语表 | 概念混乱、跨阶段复习时 |
| [sample-data/README.md](./sample-data/README.md) | 样例数据准备说明 | 开始做 RAG、Agent、Eval 项目前 |
| [CLAUDE.md](./CLAUDE.md) | 给 Claude Code / Codex 这类代理看的仓库工作说明 | 让 AI 在本仓库协作前 |

## 仓库结构

```text
phase1-llm-basics/
phase2-rag-systems/
phase3-ai-application-architecture/
phase4-agent-systems/
phase5-ai-engineering/
projects/
```

每个学习模块现在统一包含三类文件：

- `README.md`：该模块的学习地图
- `notes.ipynb`：该模块的核心概念与笔记框架
- `exercises.ipynb`：该模块的练习与验收入口

## 建议学习节奏

### 1. 先过地图
先读路线图，知道每个阶段解决什么问题，不要一上来埋头做 notebook。

### 2. 再过模块
每个模块建议按这个顺序：
- 先读 `README.md`
- 再看 `notes.ipynb`
- 最后做 `exercises.ipynb`

### 3. 每阶段做一次验收
做完一个阶段后，用 [阶段验收评分表](./docs/scorecard.md) 自评一次。

### 4. 用项目把知识串起来
完成对应阶段后，进入 [projects](./projects/) 做项目实战，而不是只停留在概念理解。

## 推荐学习路径

```text
Phase 1  理解 Claude、prompt、API
Phase 2  跑通 RAG，理解检索与生成的边界
Phase 3  学会从系统视角设计 AI App
Phase 4  学会 Tool Use、工作流与 Agent 控制
Phase 5  建立 eval、trace、观测与回归意识
```

## 项目入口

- [Project 1: RAG 知识库](./projects/project1-rag-knowledge-base/README.md)
- [Project 2: Tool Agent](./projects/project2-tool-agent/README.md)
- [Project 3: 可上线 AI 应用](./projects/project3-production-ai-app/README.md)

每个项目目录现在都包含：
- `README.md`：项目任务书
- `project-plan.md`：按周拆分的执行计划

## 学习辅助文档

如果你想把这个仓库真正用成“学习系统”，最值得长期维护的是这几份：

- [docs/study-progress.md](./docs/study-progress.md)：记录你现在在哪个阶段、卡在哪、下一步做什么
- [docs/stage-review-template.md](./docs/stage-review-template.md)：每学完一个阶段做一次复盘
- [docs/glossary.md](./docs/glossary.md)：统一术语，降低跨阶段切换成本
- [sample-data/README.md](./sample-data/README.md)：指导你准备最小 RAG / Agent / Eval 样例数据

## 这份仓库最适合谁

- 想系统学习 AI 应用工程，而不只想看零散教程的人
- 想从“会用模型”进阶到“能做系统”的开发者
- 想用 Claude Code / Codex 协助学习和做项目的人

## 使用建议

- 不要只看文档，要尽量把每个阶段至少做出一个最小成果。
- 不要追求一次把所有内容学完，优先做出一个可运行的东西。
- 不要只记概念，尽量记录失败案例和你自己的改进结论。
