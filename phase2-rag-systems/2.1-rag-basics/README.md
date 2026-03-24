# 2.1 RAG 基础

> 状态：学习指南已补全，可直接开始

## 学习目标

- 理解 RAG 的完整链路：摄取、分块、索引、检索、生成
- 能用 LlamaIndex 跑通一个最小可用的知识问答 Demo
- 知道 chunk、top-k、prompt、引用来源分别会如何影响效果

## 先修要求

- 已完成 Phase 1：Claude 基础、Prompt Engineering、API 调用
- 能看懂基础 Python 示例
- 了解向量检索的大致概念即可，不要求先掌握向量数据库细节

## 学习资源

- LlamaIndex Python Framework 总览：https://developers.llamaindex.ai/python/framework/
- LlamaIndex Starter Tutorial：https://developers.llamaindex.ai/python/framework/getting_started/starter_example/

## 建议学习步骤

### Step 1：先建立 RAG 心智模型
把 RAG 看成两段能力：
1. 检索系统负责找到相关上下文
2. LLM 负责基于上下文组织答案

### Step 2：跑通最小链路
建议先用 3~10 篇自己熟悉的文档完成以下流程：
- 读取文档
- 分块
- 建索引
- 提问
- 查看返回答案和引用来源

### Step 3：开始做参数对照
至少对比以下变量：
- `chunk_size`：256 / 512 / 1024
- `chunk_overlap`：0 / 50 / 100
- `similarity_top_k`：3 / 5 / 8
- prompt 是否要求“必须引用来源”

### Step 4：记录失败案例
重点收集三类失败：
- 检索不到：答案空泛或答非所问
- 检索错了：拿到相关但不关键的片段
- 生成错了：检索对，但回答组织不准确

## 实操清单

- 准备一批样例文档，来源尽量单一且质量可控
- 用同一批问题重复测试，避免每次换问题导致结论不可比
- 记录“问题 -> 检索片段 -> 最终答案”三元组
- 对每次实验保存参数，方便后面做评估对照

## 完成标准

- 可以清楚解释 ingestion -> chunk -> index -> retriever -> QA 这条链路
- 能独立跑通一个最小 RAG Demo
- 至少总结出一版适合你文档类型的分块策略
- 能说清楚当前系统最主要的 2~3 个失败模式

## 常见误区

- 不要一开始就接入复杂向量数据库，先用本地最小实现把链路跑通
- 不要只看最终答案，要同时看检索结果是否合理
- 不要频繁换数据集，否则很难判断优化是否有效

## 下一步

完成本节后继续学习 [2.2 RAG 对照](../2.2-rag-comparison/README.md)，把同一个 RAG 流程分别用 LlamaIndex 和 LangChain 实现一遍。
