# Claude Code 核心架构分析

## 文档索引

| 文档 | 描述 |
|------|------|
| [01-realtime-steering.md](./01-realtime-steering.md) | 实时 Steering 与消息队列机制 |
| [02-multi-agent-architecture.md](./02-multi-agent-architecture.md) | 分层多 Agent 架构设计 |
| [03-state-machines.md](./03-state-machines.md) | 6 大核心状态机详解 |
| [04-architecture-summary.md](./04-architecture-summary.md) | 整体架构总结与设计模式 |
| [05-flow-diagrams.md](./05-flow-diagrams.md) | 详细流程图集合 |

## 分析概要

### 1. 实时 Steering 与消息队列

**核心机制**：
- **h2A 双缓冲异步队列**：使用 React useMemoCache 实现多缓冲渲染，避免 UI 阻塞
- **Promise 迭代器模式**：通过 async generator 实现惰性求值和背压控制
- **非阻塞设计**：控制消息与内容消息分离处理，超时保护机制

**关键代码位置**：
- 异步队列：`zN1` 函数
- 主循环：`for await(let r of A.structuredInput)`
- 双缓冲：`w6()` (useMemoCache)

### 2. 分层多 Agent 架构

**架构层次**：
```
Leader Agent → SubAgent → Task Agent
```

**执行模式**：
- **in-process**: 同进程执行，快速通信
- **tmux**: tmux 会话隔离，独立终端
- **remote**: 远程连接，跨机器执行

**关键特性**：
- 任务调度器自动分配 Agent 类型
- 独立状态存储实现隔离
- 指数退避自动重试机制

### 3. 状态机与可视化调试

**6 大核心状态机**：

| 状态机 | 状态 | 用途 |
|--------|------|------|
| MCP 服务器 | pending/connected/needs-auth/failed/disabled | 管理 MCP 连接 |
| Tool 执行 | pending/progress/resolved/error | 跟踪工具状态 |
| Agent 任务 | running/pending/completed/killed | 任务生命周期 |
| 权限决策 | allow/deny/ask | 权限控制 |
| 消息压缩 | full/micro/boundary/summary | 对话历史压缩 |
| Hook 执行 | running/completed/error/blocked | 钩子系统 |

**监控导出**：
- 状态快照 API
- WebSocket 实时推送
- 指标收集 (tokens/延迟/错误率)

## 关键技术亮点

### 1. 性能优化
- **双缓冲渲染**：React useMemoCache 避免不必要的重渲染
- **虚拟滚动**：只渲染可见消息项
- **并发限制**：限制同时运行的异步迭代器数量
- **指数退避**：智能重试策略

### 2. 可靠性设计
- **超时保护**：5 秒超时防止无限等待
- **自动重试**：最大 5 次指数退避重试
- **状态隔离**：每个 Agent 独立状态存储
- **错误恢复**：优雅的错误处理和恢复机制

### 3. 可扩展性
- **插件系统**：支持动态加载技能和插件
- **MCP 协议**：标准化的工具/资源/提示接口
- **Hook 系统**：灵活的事件拦截和修改
- **多 Agent 协作**：支持 Leader-SubAgent 分层

## 监控面板集成

### 推荐数据结构
```javascript
{
  session: { id, status, messagesCount, tokensUsed },
  agents: [{ id, type, status, toolUseCount, tokens }],
  mcpServers: [{ name, status, tools, error }],
  hooks: { lastRun, totalDuration, errors }
}
```

### 实时推送
```javascript
// 状态变化事件
{
  type: "state_update",
  payload: {
    component: "mcp" | "agent" | "tool" | "hook",
    state: "...",
    detail: "..."
  }
}
```

## 参考资料

- Claude Code 文档：https://code.claude.com/docs/en/overview
- GitHub 仓库：https://github.com/anthropics/claude-code
- MCP 协议：https://modelcontextprotocol.io/

---

*分析基于 Claude Code v2.1.63 (2026-02-28 构建)*
