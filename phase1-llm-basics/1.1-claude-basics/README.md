# 1.1 Claude 基础使用

> 目标：快速建立模型心智，理解 Claude 的核心工作方式。

## 学习目标

完成本节学习后，你将能够：

1. **理解 Claude 的输入结构** - 掌握 system / user / assistant 三种消息类型的作用和用法
2. **理解 context window** - 知道上下文窗口的概念、限制和最佳实践
3. **理解 tokens** - 掌握 token 的计算方式、成本影响和优化策略

## 学习资源

### 官方课程
- **Claude 101**（Skilljar）：https://anthropic.skilljar.com/claude-101

### 补充阅读
- Claude 文档 - 概览：https://docs.anthropic.com/claude/docs
- Context windows：https://docs.anthropic.com/claude/docs/context-windows

## 学习步骤

### Step 1：观看 Claude 101 课程（约 30-60 分钟）

1. 登录 [Anthropic Skilljar](https://anthropic.skilljar.com/) 平台
2. 进入 Claude 101 课程
3. 完成课程学习，重点关注：
   - Claude 如何处理不同类型的输入
   - System prompt 的作用
   - 对话轮次的管理

### Step 2：完成学习笔记

打开 `notes.ipynb`，记录以下内容：

1. **Claude 消息结构**
   - System message 的作用和使用场景
   - User message 的格式
   - Assistant message 在多轮对话中的角色

2. **Context Window**
   - 什么是 context window
   - 不同 Claude 模型的 context window 大小
   - 如何有效利用 context window

3. **Tokens**
   - 什么是 token
   - token 与字符/单词的关系
   - token 计算工具和方法

### Step 3：完成练习

打开 `exercises.ipynb`，完成以下练习：

1. **练习 1**：消息结构实践
2. **练习 2**：Token 计算
3. **练习 3**：Context window 场景分析

## 预期产出

- [ ] 完成的学习笔记（notes.ipynb）
- [ ] 完成的练习代码（exercises.ipynb）
- [ ] 能够清晰解释 Claude 的三种消息类型
- [ ] 能够估算文本的 token 数量
- [ ] 理解 context window 对应用设计的影响

## 常见问题

### Q: System message 和 User message 有什么区别？
A: System message 用于设定 AI 的角色、行为方式和背景知识，User message 是用户的具体请求。

### Q: Token 是按字符还是按单词计算？
A: Token 不是简单的字符或单词，而是通过 tokenizer 将文本分割成的最小单位。通常英文约 4 个字符 = 1 token，中文约 1-2 个字符 = 1 token。

### Q: 超出 context window 会怎样？
A: 超出 context window 会导致早期的消息被截断，可能丢失重要上下文。需要合理设计对话历史管理策略。

## 下一步

完成本节学习后，继续学习：
- **1.2 Prompt Engineering** - 掌握提示词工程技巧
- **1.3 Claude API** - 学习如何通过 API 调用 Claude