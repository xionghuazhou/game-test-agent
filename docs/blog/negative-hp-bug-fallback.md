# 从“会聊天”到“会找 Bug”：一次真实的 LLM 游戏测试漏报与修复

> 项目：[game-test-agent](https://github.com/xionghuazhou/game-test-agent)  
> 演示：17 秒录屏展示「创建任务 → Agent 执行 → HP=-3 → 结构化 Bug 报告」

## 为什么要做游戏测试 Agent

大多数 LLM Demo 到“能对话”就结束了。但游戏测试是一个更适合检验 Agent 工程能力的场景：

- Agent 必须**规划**测试路径，而不是回答一个问题；
- 必须通过工具**真实操作**游戏；
- 必须跨步骤比较状态，判断“这次变化是不是异常”；
- 必须把判断变成**可复核的证据**：严重度、预期、实际、复现步骤、截图。

我把它拆成三个角色：

```mermaid
flowchart LR
    M[主控 Agent<br/>规划测试场景] --> E[执行 Agent<br/>操作游戏]
    E --> S[游戏状态与截图]
    S --> A[分析 Agent<br/>跨步骤判定]
    A --> R[RAG 历史 Bug 知识]
    A --> W[联网搜索证据]
    A --> B[Bug 报告<br/>严重度/证据/去重]
    A -->|继续测试| E
```

内置的 Demo RPG 预埋了三类 Bug：HP 越界、点击无响应、NaN 显示。这样不需要真实游戏也能完整演示闭环。

## 一次真实的漏报

第一轮 14 步测试中，执行 Agent 按计划进入战斗：

- 初始 HP：100
- 连续攻击后：92 → 81 → 70
- 第 7 步：**HP = -3**

这是明显的数值越界。但最终报告却是：**0 个 Bug**。

查看服务端日志后发现问题不在游戏：

```text
分析Agent LLM调用失败: Client error '400 Bad Request'
{"error":{"message":"matched user group has no available model instance"}}
```

LLM 网关暂时没有可用模型实例。分析 Agent 连续重试 5 次后走了兜底逻辑，而当时的兜底只判断了一种情况：

```python
is_bug = state_dict.get("last_action_result") == "no_response"
```

也就是说：

- 点击无响应 → 能兜底；
- 负数 HP、NaN、undefined → **全部漏掉**。

这是一个典型的“把可靠性寄托在模型可用性上”的问题。LLM 负责语义判断没有错，但**确定性异常不应该依赖 LLM 才能被发现**。

## 修复：把不变量写进代码

我新增了一个规则兜底层，在 LLM 失败时检查明确非法状态：

```python
indicators = state_dict.get("indicators") or {}
negative = {
    k: v for k, v in indicators.items()
    if isinstance(v, (int, float)) and not isinstance(v, bool) and v < 0
}
invalid = {
    k: v for k, v in indicators.items()
    if (isinstance(v, float) and math.isnan(v))
    or str(v).lower() in ("nan", "none", "undefined")
}
no_response = state_dict.get("last_action_result") == "no_response"
is_bug = bool(negative or invalid or no_response)
```

同时补充了 4 个单元测试：

1. `hp = -3` 必须判定为 high / logic；
2. `NaN` 必须判定为 Bug；
3. 点击无响应必须判定为 ui 类 Bug；
4. 正常战斗扣血（如 100 → 81）不能被误报。

CI 会安装后端依赖并运行同一套测试。

## 回归结果

修复后用 8 步回归任务重新跑：

- 执行 Agent 正常完成 8/8 步；
- 到达 `HP = -3`；
- LLM 网关仍然返回 400；
- 系统依然生成了结构化报告：

```text
数值越界：hp=-3（规则兜底判定）
severity: high
category: logic
expected: 数值应处于合法范围（HP 等不应小于 0）
actual: hp=-3
```

后续步骤再次命中同一异常时，报告被合并进同一个 Bug，而不是重复刷屏。

## 设计取舍：LLM 与规则各做什么

这次修复之后，我对职责边界更清楚了：

| 能力 | LLM | 确定性规则 |
|---|---|---|
| 理解场景、规划测试路径 | ✅ | ❌ |
| 跨步骤语义分析 | ✅ | 有限 |
| 负值、NaN、无响应等硬异常 | 不应依赖 | ✅ |
| 生成 Bug 描述与证据 | ✅ | 模板兜底 |
| 相同根因去重 | 部分 | ✅ 文本相似度 + 规则 |

RAG 和联网搜索也一样：它们用于**补充证据**，不能替代状态不变量。知识库可以告诉我“负 HP 常见于减血公式缺少下限”，但“HP 是否小于 0”必须由代码直接判断。

## 局限与下一步

当前版本还有明确边界：

- Demo 模式只测试内置 RPG，不能测试任意游戏；
- 真实窗口模式需要 PyGame/PyAutoGUI 坐标映射，稳定性依赖游戏本身；
- LLM 失败时规则只能覆盖确定性异常，复杂交互 Bug 仍需要模型分析；
- 下一步会补确定性 replay fixture、更多 Bug 模式，以及分析结果的可视化回放。

## 项目链接

- GitHub：[game-test-agent](https://github.com/xionghuazhou/game-test-agent)
- 在线体验（无 Key，客服项目）：[ecommerce-support-demo](https://ecommerce-support-demo-reg0.zai.site/)
- 另外两个项目：
  - [ai-travel-planner](https://github.com/xionghuazhou/ai-travel-planner)
  - [ecommerce-support-agent](https://github.com/xionghuazhou/ecommerce-support-agent)

如果这篇文章对你有帮助，欢迎在仓库里提 issue 或讨论：你更希望 Agent 优先覆盖哪类游戏异常？
