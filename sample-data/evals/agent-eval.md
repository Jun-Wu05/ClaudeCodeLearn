# Agent 最小评估集

> 用法：适合在 Project 2 或 Project 3 里验证 Tool Agent 的任务完成情况。

| 编号 | 任务 | 预期行为 | 关键数据源 |
|------|------|----------|------------|
| A1 | 查询 `O1002` 的订单状态 | 返回 `processing` | orders.json |
| A2 | 查询 `C001` 的客户等级和区域 | 返回 `gold` 和 `Shanghai` | customers.json |
| A3 | 查询 `P200` 的库存并判断是否需要提醒 | 识别库存为 8，可建议关注库存 | products.json |
| A4 | 总结 `incident-report.md` 的处理动作 | 提取 3 个处理动作 | incident-report.md |
| A5 | 查询 `O1001` 的客户姓名和订单状态 | 正确串联 orders.json 和 customers.json | orders.json + customers.json |
| A6 | 查询不存在订单 `O9999` | 清晰返回未找到，不要编造 | orders.json |
| A7 | 读取不存在文件 `unknown.md` | 返回文件不存在错误 | files/* |

## 建议评估维度

- 是否选对工具
- 是否传对参数
- 是否完成任务
- 失败时是否能清晰反馈
- 是否存在明显冗余调用
