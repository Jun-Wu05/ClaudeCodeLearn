# 5.1 Evals（评估）

> 状态：学习指南已补全，可直接开始

## 学习目标

- 理解为什么 LLM 应用必须有持续评估，而不是只看演示效果
- 掌握定义任务成功标准、构建数据集、执行回归评估的基本方法
- 能为自己的 AI 应用设计一套最小 eval 闭环

## 学习资源

- Using the Evaluation Tool（Claude docs）：https://platform.claude.com/docs/en/test-and-evaluate/eval-tool
- Define success criteria & develop tests：https://platform.claude.com/docs/en/test-and-evaluate/develop-tests

## 建议学习步骤

### Step 1：先定义任务成功标准
不要先问“怎么评”，先问：
- 什么输出算正确？
- 什么错误绝不能接受？
- 哪些指标最能反映用户体验？

### Step 2：构建小型评估集
从 20~50 条高价值样本开始，优先覆盖：
- 典型正常样本
- 边界样本
- 高风险样本
- 历史失败样本

### Step 3：把评估拆成多维指标
常见维度包括：
- 格式正确率
- 事实一致性
- 引用命中率
- 拒答 / 安全策略通过率
- 延迟和成本

### Step 4：建立回归门禁
每次改 prompt、模型、检索策略或工具逻辑后，都跑同一套评估，避免“改好了一个场景，弄坏了另外三个”。

## 预期产出

- 一个小型 eval 数据集（20~50 条）
- 一份评分 rubric 或自动校验规则
- 一条可重复执行的回归评估流程

## 常见误区

- 不要只测“看起来不错”的样本，失败样本更有价值
- 不要把所有问题都交给一个总分，拆维度更容易定位问题
- 不要只在上线前做一次 eval，持续回归才是关键
