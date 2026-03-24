# 2.2 RAG 对照

> 状态：学习指南已补全，可直接开始

## 学习目标

- 对比 LlamaIndex 和 LangChain 在 RAG 场景中的职责边界
- 理解两个框架在数据处理、检索、链路编排上的差异
- 形成自己的选型标准，而不是只看社区热度

## 先修要求

- 已完成 [2.1 RAG 基础](../2.1-rag-basics/README.md)
- 至少亲手跑通过一次 LlamaIndex 最小 RAG

## 学习资源

- LangChain RAG 教程：https://docs.langchain.com/oss/python/langchain/rag
- 回顾 LlamaIndex Starter Tutorial：https://developers.llamaindex.ai/python/framework/getting_started/starter_example/

## 对照维度

- 数据加载：文档读取方式是否直观
- 文档分块：chunk 抽象是否清晰、是否容易替换
- 索引与检索：默认能力、调参入口、可观察性
- 提示词注入：上下文如何进入模型调用
- 扩展性：后续接 Agent、工具、评估时是否顺手

## 建议学习步骤

### Step 1：固定实验条件
为了保证对照有意义，请固定以下内容：
- 同一批文档
- 同一组问题
- 相近的 chunk 参数
- 相同或等价的模型配置

### Step 2：分别实现最小版本
- 用 LlamaIndex 实现文档加载、索引、查询
- 用 LangChain 实现加载、分块、向量存储、检索问答

### Step 3：比较开发体验
重点回答：
- 哪个更快跑通最小闭环？
- 哪个更容易定位问题？
- 哪个更符合你对“组件化”的预期？

### Step 4：比较进阶扩展
从“后续要接什么”来判断：
- 如果重点是检索质量和索引能力，LlamaIndex 往往更顺
- 如果重点是复杂工作流、工具调用、Agent 组合，LangChain 生态通常更广

## 预期产出

- 在 LlamaIndex 和 LangChain 中各实现一次同样的 RAG
- 一份对比表：组件、代码量、调试体验、扩展性、适用场景
- 一条明确结论：你当前项目更适合哪套主框架，为什么

## 建议输出模板

```text
维度 | LlamaIndex | LangChain | 我的结论
-----|------------|-----------|----------
跑通速度 |            |           |
检索抽象 |            |           |
可扩展性 |            |           |
调试体验 |            |           |
适合场景 |            |           |
```

## 常见误区

- 不要只比较代码行数，调试和扩展成本通常更关键
- 不要在两个框架里用完全不同的数据和 prompt 做对比
- 不要追求“一套框架包打天下”，实际项目混合使用也很常见
