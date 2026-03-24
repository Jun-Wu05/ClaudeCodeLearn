# 5.2 Observability（可观测性）

> 状态：学习指南已补全，可直接开始

## 学习目标

- 理解 LLM 应用的可观测性为什么不止是“打印日志”
- 掌握 tracing、指标、错误分类在 AI 系统中的作用
- 能设计一套最小但实用的监控面板

## 学习资源

- LangSmith 文档入口：https://docs.langchain.com/langsmith/home

## 你需要观察什么

### 1. 请求链路
至少能回放：
- 输入 prompt
- 检索内容
- 工具调用
- 模型输出
- 最终返回给用户的结果

### 2. 运行指标
至少记录：
- 延迟
- 成本 / token 使用
- 错误率
- 重试次数
- 检索命中率

### 3. 质量信号
结合 eval 与线上日志，重点观察：
- 幻觉是否集中在某类问题
- 某些工具是否高频失败
- 哪个 prompt 版本带来了回归

## 建议学习步骤

### Step 1：先把 trace 打通
无论你用 LangSmith 还是自建日志，先确保一条请求从入口到输出可回放。

### Step 2：定义统一日志字段
建议至少包含：
- request_id
- session_id 或 user_id
- model_name
- prompt_version
- retrieval_ids
- tool_calls
- latency_ms
- total_tokens
- error_type

### Step 3：搭建最小 dashboard
第一版面板只看 4 类指标就够：
- 延迟
- 成本
- 错误率
- 质量相关指标

## 预期产出

- tracing：每次请求的 prompt / retrieval / tool 调用链路可回放
- dashboard：延迟、成本、错误率、检索命中率
- 一份日志字段规范

## 常见误区

- 不要一开始就堆满几十个指标，先看对决策有帮助的数据
- 不要只记录最终答案，AI 系统最重要的是中间过程可追溯
- 不要把可观测性和 eval 分开看，它们最好形成闭环
