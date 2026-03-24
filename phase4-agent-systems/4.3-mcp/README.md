# 4.3 MCP (Model Context Protocol)

> 状态：学习指南已补全，可直接开始

## 学习目标

- 理解 MCP 为什么能把模型和外部能力解耦
- 掌握 MCP server / client 的基本通信模型
- 理解三类 primitives：tools / resources / prompts 的适用场景

## 学习资源

- Introduction to MCP（Skilljar）：https://anthropic.skilljar.com/introduction-to-model-context-protocol
- MCP Advanced Topics（Skilljar）：https://anthropic.skilljar.com/model-context-protocol-advanced-topics

## 先建立正确心智

MCP 可以理解成“模型访问外部上下文和能力的统一接口层”。
它解决的不是某一个工具怎么写，而是不同宿主、不同客户端、不同能力之间如何用一致协议协作。

## 三类 primitives 怎么理解

- `tools`：让模型触发动作，适合查询、执行、写回、调用外部系统
- `resources`：让模型读取上下文，适合文件、文档、数据库视图、配置项
- `prompts`：把常用交互模板沉淀为可复用的提示入口

## 建议学习步骤

### Step 1：先跑通一个最小 server
目标不是做复杂业务，而是理解协议流：
- server 暴露能力
- client 发现能力
- 模型消费这些能力完成任务

### Step 2：分别做一个 tool、resource、prompt
建议从最简单的例子开始：
- tool：读取天气或搜索本地数据
- resource：暴露一份 markdown 文档
- prompt：提供一个固定的代码审查模板

### Step 3：对比和传统工具接入的区别
重点观察：
- 能力发现是否更统一
- 上下文接入是否更标准
- 复用和组合是否更容易

## 预期产出

- 跑通一个 MCP server（Python SDK）+ 一个 client
- 总结 MCP 三个 primitives 的适用场景
- 一份最小示例说明：请求流、返回流、错误处理

## 常见误区

- MCP 不是“更多工具调用”，它更强调协议标准化
- 不是所有功能都应该做成 tool，静态内容更适合 resource
- 不要一开始就做复杂权限控制，先把最小通信闭环跑通
