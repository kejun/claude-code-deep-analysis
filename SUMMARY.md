# Claude Code 15 大关键机制详解

> 执行摘要 · 核心发现 · 代码位置索引

---

## 1️⃣ 实时 Steering 与消息队列

**核心代码位置：** `src/main.tsx`, `src/query.ts`, `src/ink/`

**关键机制：**
- h2A 双缓冲异步队列（避免渲染闪烁）
- Promise 迭代器模式（非阻塞流式处理）
- React useMemoCache 并发限制生成器

**性能指标：**
- 零延迟感知（用户输入立即响应）
- 支持多路消息流 interleaved 处理
- 批量更新减少 React 重渲染次数

**详细文档：** [architecture/01-realtime-steering.md](architecture/01-realtime-steering.md)

---

## 2️⃣ 分层多 Agent 架构

**核心代码位置：** `src/coordinator/`, `src/tasks/`, `src/remote/`

**三层设计：**
```
Leader Agent (nO 主循环) → SubAgent → Task Agent
```

**执行模式：** in-process / tmux / remote

**异常恢复：** 指数退避重试（1s→2s→4s→8s→16s，最大 30s）

**详细文档：** [architecture/02-multi-agent-architecture.md](architecture/02-multi-agent-architecture.md)

---

## 3️⃣ 智能上下文压缩

**核心代码位置：** `src/context/compression/`, `src/context.ts`

**触发阈值：** Token 使用率 > 92%

**4 级压缩策略：**
| 级别 | 策略 | 压缩率 | 信息损失 |
|------|------|--------|----------|
| L1 | 移除空白冗余 | 10-15% | 无 |
| L2 | 摘要化历史 | 30-40% | 低 |
| L3 | 提取关键决策 | 50-60% | 中 |
| L4 | 语义压缩 | 70-80% | 高 |

**详细文档：** [context-security/01-context-compression.md](context-security/01-context-compression.md)

---

## 4️⃣ 6 层权限验证 + 沙箱安全

**核心代码位置：** `src/services/permissions/`, `src/tools/BashTool/`

**6 层架构：**
```
UI 输入 → 意图识别 → 工具调用 → 执行前 → 沙箱 → 输出过滤
```

**Layer 1:** 命令注入检测（rm -rf /、curl|bash 等）
**Layer 2:** 危险意图识别（delete、overwrite 等）
**Layer 3:** 工具白名单检查
**Layer 4:** 文件路径/命令风险检查
**Layer 5:** 进程隔离 + 资源限制（512MB/50% CPU）
**Layer 6:** 敏感信息过滤（password/api_key/token）

**详细文档：** [context-security/02-security-layers.md](context-security/02-security-layers.md)

---

## 5️⃣ 工具执行框架（6 阶段管道）

**核心代码位置：** `src/Tool.ts`, `src/tools/`

**6 阶段：** Discovery → Validation → Permission → Allocation → Concurrency → Cleanup

**并发控制：** 上限 10，支持 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 环境变量

**独立错误域：**
- 只读工具错误 → 取消其他只读，写操作继续
- 写操作错误 → 仅影响当前工具
- 破坏性错误 → 紧急停止，人工介入

**详细文档：** [tool-system/tool-execution-framework.md](tool-system/tool-execution-framework.md)

---

## 6️⃣ Edit 强制先读后写

**核心代码位置：** `src/tools/FileEditTool.tsx`

**行级 SHA256 hash 验证：**
```typescript
// 验证编辑基于最新状态
for (const change of edit.changes) {
  const expectedHash = lineHashes[change.lineNumber]
  if (expectedHash !== change.expectedHash) {
    throw new Error('文件已被修改，请重新读取后编辑')
  }
}
```

**设计哲学：** 确保编辑操作的确定性和可恢复性

**详细文档：** [design-philosophy/01-hidden-features.md](design-philosophy/01-hidden-features.md)

---

## 7️⃣ 17 个 Hooks 生命周期

**核心代码位置：** `src/utils/hooks.ts`

| 阶段 | Hook 事件 |
|------|-----------|
| 会话 | on_session_start/end |
| 用户输入 | before/after_user_message |
| 工具 | before/after_tool_use, on_tool_error |
| 命令 | before/after_command |
| 文件 | before/after_file_read/write |
| 计划 | on_plan_mode_enter/exit |
| 错误 | on_error |
| 审计 | on_audit_log |

**详细文档：** [design-philosophy/02-hooks-governance.md](design-philosophy/02-hooks-governance.md)

---

## 8️⃣ Skills 作为 Meta-Tool

**核心代码位置：** `src/skills/`

**自动发现路径：**
- `~/.claude/skills/`
- `./.claude/skills/`
- `/opt/claude/skills/`

**效果：** Prompt 从 2000+ tokens 降至 200 tokens（降低 90%）

**详细文档：** [design-philosophy/03-skills-meta-tool.md](design-philosophy/03-skills-meta-tool.md)

---

## 9️⃣ 6 大状态机

**核心代码位置：** `src/state/`

1. **MCP 连接状态机**
2. **Tool 执行状态机**
3. **Agent 任务状态机**
4. **权限决策状态机**
5. **消息压缩状态机**
6. **Hook 执行状态机**

**监控导出：** WebSocket 实时推送 + Prometheus 指标

**详细文档：** [architecture/03-state-machines.md](architecture/03-state-machines.md)

---

## 🔟 CLAUDE.md 持久化记忆

**核心代码位置：** `src/memdir/`, `src/context/`

**三层级联：** 系统 → 用户 → 项目

**学习循环：** 对话 → 提取经验 → 更新记忆 → 语义检索 → 下一轮对话

**详细文档：** [context-security/03-claude-md-memory.md](context-security/03-claude-md-memory.md)

---

## 1️⃣1️⃣ System Prompt 分层注入

**核心代码位置：** `src/context/`, `src/query.ts`

**6 层结构：**
1. 系统基础 Prompt（固定）
2. 工作流 Prompt（动态）
3. 环境信息（每轮更新）
4. 记忆检索（语义搜索）
5. Start Reminder（每轮注入）
6. End Reminder（每轮注入）

**详细文档：** [rebuild-guide/03-agent-loop.md](rebuild-guide/03-agent-loop.md)

---

## 1️⃣2️⃣ 极简 Harness 哲学

**核心洞察：** 90% 生产场景只需 **1 个健壮 Agent Loop + 一组可靠工具**

**无需：** 复杂 RAG、向量数据库、知识图谱、微服务

**MVP 方案：** ~1000 行核心代码，3 天完成

**详细文档：** [rebuild-guide/01-overview.md](rebuild-guide/01-overview.md)

---

## 1️⃣3️⃣ MCP 深度集成

**核心代码位置：** `src/services/mcp/client.ts` (119K 行)

**能力：**
- OAuth 认证
- SSE 传输
- 工具发现与调用
- 40+ 工具通过 MCP 扩展

**详细文档：** [tool-system/tool-ecosystem-concurrency.md](tool-system/tool-ecosystem-concurrency.md)

---

## 1️⃣4️⃣ React UI 组件系统

**核心代码位置：** `src/components/`, `src/screens/REPL.tsx`

**规模：** 146+ 组件，87+ Hooks

**特性：** 虚拟滚动优化、组件化终端 UI（Ink 框架）

**详细文档：** [rebuild-guide/07-ui-implementation.md](rebuild-guide/07-ui-implementation.md)

---

## 1️⃣5️⃣ 开源重建实战路线

**参考仓库：**
- `shareAI-lab/claude-code-reverse`（完整还原）
- `QuantaAlpha/claude-code`（零配置 CLI）

**分层理解法：**
- Level 1: 入口理解（1 天）
- Level 2: 核心循环（3 天）
- Level 3: 工具系统（5 天）
- Level 4: UI 系统（3 天）
- Level 5: 服务层（5 天）

**详细文档：** [rebuild-guide/](rebuild-guide/) 完整 11 份指南

---

## 📁 完整文档索引

| 目录 | 文档 | 说明 |
|------|------|------|
| [architecture/](architecture/) | 6 份 | 核心架构分析 |
| [context-security/](context-security/) | 6 份 | 上下文与安全 |
| [tool-system/](tool-system/) | 5 份 | 工具系统 |
| [design-philosophy/](design-philosophy/) | 5 份 | 设计哲学 |
| [rebuild-guide/](rebuild-guide/) | 11 份 | 实战指南 |

**总计：** 33 份文档，309KB，514K 行源码分析

---

*最后更新：2026-04-01 · OpenClaw 多代理协作分析*
