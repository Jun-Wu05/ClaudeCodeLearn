# 4.2 LangGraph

> 状态：学习指南已补全，可直接开始

## 学习目标

- 掌握 LangGraph 中“节点 + 边 + 状态”的工作方式
- 理解何时该用图工作流，而不是简单链式调用
- 实现一个支持 human-in-the-loop 的最小 agent graph

## 学习资源

- LangGraph Overview：https://docs.langchain.com/oss/python/langgraph/overview
- LangGraph Quickstart：https://docs.langchain.com/oss/python/langgraph/quickstart

## 为什么要学 LangGraph

当任务具备以下特征时，图结构比线性链更合适：
- 有分支判断
- 需要循环重试
- 有人工审批节点
- 不同步骤依赖不同上下文

## 建议学习步骤

### Step 1：实现最小图
推荐从这 4 个节点开始：
- `planner`
- `tool_runner`
- `verifier`
- `final_response`

### Step 2：显式设计状态
状态里至少包含：
- 用户目标
- 当前计划
- 已执行工具结果
- 验证结论
- 是否需要人工确认

### Step 3：加入人工介入节点
让系统在以下情况暂停：
- 将执行高风险操作
- 信息不足
- 验证失败
- 成本或耗时超阈值

## 预期产出

- 一个最小 agent graph：planner -> tool -> verifier -> final
- 至少一个 human-in-the-loop 节点
- 一份状态字段清单和节点职责说明

## 常见误区

- 不要把所有逻辑都塞进一个节点，那样图只是换皮的脚本
- 不要忽略状态定义，状态混乱会让图变得难以维护
- 不要一开始就追求复杂分支，先把最小闭环跑通
