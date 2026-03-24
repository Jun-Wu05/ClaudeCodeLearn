# sample-data

> 这个目录现在已经放入一批“最小可直接用”的样例数据，目标是降低你开始做 Project 1、Project 2、Project 3 时的启动成本。

## 当前结构

```text
sample-data/
  rag/
    docs/
      onboarding-guide.md
      release-process.md
      support-faq.md
    questions.md
  agent/
    db/
      customers.json
      orders.json
      products.json
    files/
      incident-report.md
      sprint-notes.md
    tasks.md
  evals/
    rag-eval.md
    agent-eval.md
```

## 怎么用

### 做 Project 1：RAG 知识库

优先使用：
- `sample-data/rag/docs/`
- `sample-data/rag/questions.md`
- `sample-data/evals/rag-eval.md`

适合练习：
- 文档加载
- 分块
- 建索引
- 问答
- 引用来源
- 拒答

### 做 Project 2：Tool Agent

优先使用：
- `sample-data/agent/db/`
- `sample-data/agent/files/`
- `sample-data/agent/tasks.md`
- `sample-data/evals/agent-eval.md`

适合练习：
- 工具 schema 设计
- 多步任务
- 文件读取
- mock 数据库查询
- verifier / human-in-the-loop

### 做 Project 3：可上线 AI 应用

建议同时使用：
- `rag/` 里的文档和问题
- `agent/` 里的数据和任务
- `evals/` 里的最小评估集

适合练习：
- 主链路
- 评估
- trace
- 错误定位

## 设计原则

- 数据量不大，但足够支持最小项目和对比实验
- 主题相对统一，方便做参数调优和错误分析
- 样本里同时包含正常场景和应该失败 / 拒答的场景

## 下一步如果还要扩充

- 在 `rag/docs/` 继续加同主题文档
- 在 `rag/questions.md` 继续补固定问题
- 在 `agent/tasks.md` 增加更多异常任务
- 在 `evals/` 里补更正式的评分字段
