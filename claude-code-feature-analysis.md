# Claude Code 功能特性分析报告

> 项目来源：https://github.com/kejun/claude-code  
> 分析日期：2026-04-01  
> 代码版本：999.0.0-restored（源码研究版）

---

## 一、项目概述

Claude Code 是 Anthropic 官方推出的终端 AI 编程助手 CLI 工具，深度集成 Claude 模型，支持代码编写、调试、重构、代码审查、多代理协作等复杂工程任务。

### 核心指标

| 维度 | 数量 |
|------|------|
| 总文件数 | 1,903 |
| TypeScript 文件 | 1,884 |
| 代码行数 | ~512,000+ |
| CLI 命令 | 103+ |
| 工具（Tools） | 44+ |
| 服务（Services） | 38+ |
| React 组件 | 146+ |
| React Hooks | 87+ |
| 工具函数模块 | 298+ |

---

## 二、核心功能列表

### 2.1 代码操作能力

| 功能 | 工具/命令 | 说明 |
|------|-----------|------|
| 文件读取 | `FileReadTool` | 读取单个或多个文件内容 |
| 文件编辑 | `FileEditTool` | 基于 diff 的精确编辑 |
| 文件写入 | `FileWriteTool` | 创建或覆盖文件 |
| 全局搜索 | `GrepTool` | 使用 ripgrep 进行代码搜索 |
| 文件查找 | `GlobTool` | 基于模式匹配查找文件 |
| Notebook 编辑 | `NotebookEditTool` | Jupyter Notebook 编辑 |

### 2.2 命令执行能力

| 功能 | 工具/命令 | 说明 |
|------|-----------|------|
| Bash 执行 | `BashTool` | 执行 shell 命令，支持后台任务 |
| PowerShell 执行 | `PowerShellTool` | Windows PowerShell 支持 |
| REPL 执行 | `REPLTool` | 交互式解释器（内部工具） |

### 2.3 网络与外部服务

| 功能 | 工具/命令 | 说明 |
|------|-----------|------|
| 网页抓取 | `WebFetchTool` | 获取网页内容 |
| 网络搜索 | `WebSearchTool` | 执行网络搜索查询 |
| 浏览器控制 | `WebBrowserTool` | 浏览器自动化 |
| MCP 集成 | `MCPTool` | Model Context Protocol 支持 |

### 2.4 任务与代理系统

| 功能 | 工具/命令 | 说明 |
|------|-----------|------|
| 任务创建 | `TaskCreateTool` | 创建后台任务 |
| 任务管理 | `TaskListTool`, `TaskGetTool`, `TaskUpdateTool`, `TaskStopTool` | 任务生命周期管理 |
| 子代理 | `AgentTool` | 启动子代理处理子任务 |
| 技能系统 | `SkillTool`, `DiscoverSkillsTool` | 加载和执行技能 |
| 工作流 | `WorkflowTool` | 复杂工作流编排 |

### 2.5 协作与计划模式

| 功能 | 工具/命令 | 说明 |
|------|-----------|------|
| 计划模式 | `EnterPlanModeTool`, `ExitPlanModeTool` | 先规划后执行 |
| 工作树 | `EnterWorktreeTool`, `ExitWorktreeTool` | 多工作区切换 |
| 团队协作 | `TeamCreateTool`, `TeamDeleteTool` | 多代理协作 |
| 消息发送 | `SendMessageTool` | 代理间通信 |

### 2.6 Git 与代码审查

| 命令 | 说明 |
|------|------|
| `/commit` | 自动生成提交信息并提交 |
| `/diff` | 查看代码变更 |
| `/review` | 代码审查 |
| `/branch` | 分支管理 |
| `/pr_comments` | PR 评论处理 |
| `/autofix-pr` | 自动修复 PR 问题 |

### 2.7 配置与管理

| 命令 | 说明 |
|------|------|
| `/config` | 配置管理 |
| `/model` | 模型选择与切换 |
| `/permissions` | 权限模式配置 |
| `/mcp` | MCP 服务器管理 |
| `/skills` | 技能管理 |
| `/plugins` | 插件管理 |
| `/memory` | 记忆系统管理 |

---

## 三、支持的模型和 API

### 3.1 主要 API 集成

| 服务 | SDK/模块 | 说明 |
|------|----------|------|
| Anthropic API | `@anthropic-ai/sdk` | 主要 Claude 模型调用 |
| AWS Bedrock | `@aws-sdk/client-bedrock-runtime` | AWS 托管模型 |
| Google Auth | `google-auth-library` | Google 服务认证 |

### 3.2 模型管理

- **动态模型切换**：通过 `/model` 命令或配置切换不同 Claude 模型
- **Thinking Config**：支持扩展思考模式配置
- **成本追踪**：`src/cost-tracker.ts` 实时追踪 token 使用和成本

### 3.3 API 特性

```typescript
// 核心 API 客户端：src/services/api/claude.ts
- 流式响应处理
- 自动重试逻辑（withRetry）
- 错误分类与处理
- Token 计数与预算控制
- 提示词转储（dumpPrompts）
```

---

## 四、工具集成能力

### 4.1 工具系统架构

```typescript
// src/Tool.ts - 工具接口定义
export type Tool<Input, Output, P extends ToolProgressData> = {
  name: string
  aliases?: string[]
  
  // 核心执行方法
  call(args: z.infer<Input>, context: ToolUseContext, canUseTool: CanUseToolFn): Promise<ToolResult<Output>>
  
  // 并发和安全声明
  isConcurrencySafe(input: z.infer<Input>): boolean
  isReadOnly(input: z.infer<Input>): boolean
  isDestructive?(input: z.infer<Input>): boolean
  
  // 输入验证 Schema
  readonly inputSchema: Input
}
```

### 4.2 工具执行流程

```
用户请求
  ↓
Query Engine 解析
  ↓
工具选择（基于 LLM 决策）
  ↓
权限检查（PreToolUse Hooks）
  ↓
并发执行（安全工具并行，破坏性工具串行）
  ↓
结果聚合（PostToolUse Hooks）
  ↓
继续对话或结束
```

### 4.3 MCP（Model Context Protocol）集成

**核心文件**：`src/services/mcp/client.ts` (3,348 行)

| 功能 | 说明 |
|------|------|
| 服务器管理 | stdio / SSE / HTTP 多种连接方式 |
| 动态发现 | 自动发现 MCP 服务器的工具和资源 |
| OAuth 认证 | 支持 OAuth 2.0 认证流程 |
| 结构化内容 | 支持图片、文件等富内容 |
| 资源操作 | `ListMcpResourcesTool`, `ReadMcpResourceTool` |

### 4.4 LSP（Language Server Protocol）支持

- **文件**：`src/services/lsp/`
- 代码智能感知
- 错误诊断
- 代码跳转

---

## 五、多代理协作系统

### 5.1 任务类型

| 类型 | 说明 |
|------|------|
| `local_bash` | 本地 Bash 命令任务 |
| `local_agent` | 本地代理任务 |
| `remote_agent` | 远程代理任务 |
| `in_process_teammate` | 进程内队友任务（多代理协作） |
| `local_workflow` | 本地工作流任务 |
| `monitor_mcp` | MCP 监控任务 |

### 5.2 任务状态机

```
pending → running → completed / failed / killed
```

### 5.3 协调器模式（Coordinator Mode）

**文件**：`src/coordinator/coordinatorMode.ts`

- 多代理任务分配
- 代理间通信协调
- 结果聚合与冲突解决

### 5.4 代理间通信

- `SendMessageTool`：发送消息到其他代理
- `TeamCreateTool` / `TeamDeleteTool`：团队管理
- 共享状态管理（AppState）

---

## 六、权限系统

### 6.1 权限模式

| 模式 | 说明 |
|------|------|
| `default` | 敏感操作需用户确认 |
| `bypassPermissions` | 自动批准所有操作（危险模式） |
| `dontAsk` | 当前会话内不再询问 |
| `acceptEdits` | 仅自动批准非破坏性操作 |
| `plan` | 先显示计划，等待确认 |
| `auto` | 通过分类器自动决策 |

### 6.2 权限检查流程

```
工具调用请求
  ↓
1. 查找匹配的权限规则（allow/deny）
  ↓
2. 执行 PreToolUse hooks
  ↓
3. 根据权限模式评估
  ├── bypassPermissions/dontAsk → 直接批准
  ├── acceptEdits → 检查是否破坏性操作
  ├── plan → 显示计划并等待确认
  └── default → 提示用户
  ↓
4. 返回 PermissionResult { approved, reason }
```

### 6.3 文件系统权限

**文件**：`src/utils/permissions/filesystem.ts` (62,254 行)

- 路径验证与限制
- 读写权限分离
- 危险路径保护

### 6.4 Bash 命令分类

**文件**：`src/utils/permissions/yoloClassifier.ts` (52,160 行)

- 危险命令检测
- 自动分类器（TRANSCRIPT_CLASSIFIER）
- 命令安全评级

---

## 七、Hooks 机制

### 7.1 Hook 事件类型

| 事件 | 触发时机 |
|------|----------|
| `PreToolUse` | 工具调用前，可修改输入参数 |
| `PostToolUse` | 工具调用成功后 |
| `PostToolUseFailure` | 工具执行失败后 |
| `UserPromptSubmit` | 用户提交消息时 |
| `SessionStart` | 会话开始时 |
| `Setup` | 应用初始化期间 |
| `PermissionDenied` | 权限被拒绝时 |
| `Notification` | 通知事件 |
| `SubagentStart` | 子代理启动时 |
| `PreCompact` / `PostCompact` | 上下文压缩前后 |

### 7.2 Hook 执行流程

```typescript
// 1. 从配置获取匹配的 hooks
// 2. 按优先级排序
// 3. 顺序执行，支持提前终止
// 4. 每个 hook 可返回：
//    - continue: false  → 停止后续 hooks
//    - decision: 'block' → 拒绝工具调用
//    - updatedInput      → 修改工具输入参数
```

---

## 八、典型使用场景

### 8.1 日常开发

```bash
# 启动交互式会话
export ANTHROPIC_API_KEY=your_key
bun run dev

# 代码编写
"帮我创建一个 React 组件，实现用户登录表单"

# 代码审查
/review src/components/LoginForm.tsx

# 自动提交
/commit "feat: add user login form"
```

### 8.2 调试与修复

```bash
# 运行测试并修复
"运行测试并修复失败的用例"

# 性能分析
/perf-issue

# 调试工具调用
/debug-tool-call
```

### 8.3 项目管理

```bash
# 查看项目统计
/stats

# 查看成本
/cost

# 查看上下文使用
/context

# 列出打开的文件
/files
```

### 8.4 多代理协作

```bash
# 创建团队任务
/team create "实现用户认证模块"

# 分配子任务给代理
/agent "处理前端部分"

# 查看任务状态
/tasks
```

### 8.5 MCP 扩展

```bash
# 连接 MCP 服务器
/mcp add --stdio npx -y @modelcontextprotocol/server-filesystem

# 列出可用资源
/mcp resources

# 使用 MCP 工具
"读取 MCP 服务器的数据库配置"
```

---

## 九、配置和扩展方法

### 9.1 环境变量

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | Anthropic API 密钥（必须） |
| `NODE_ENV` | 运行环境（development/test/production） |
| `CLAUDE_CODE_REMOTE` | `true` 启用远程执行模式 |
| `CLAUDE_CODE_DISABLE_THINKING` | 禁用扩展思考 |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 禁用自动记忆 |
| `DISABLE_BACKGROUND_TASKS` | 禁用后台任务 |
| `USER_TYPE` | `ant` 启用内部工具 |

### 9.2 配置文件位置

- 用户配置：`~/.claude/settings.json`
- 权限规则：`~/.claude/permissions.json`
- MCP 配置：`~/.claude/mcp.json`
- 技能目录：`~/.claude/skills/`

### 9.3 插件开发

```typescript
// 插件结构
my-plugin/
├── manifest.json      // 插件元数据
├── commands/          // 自定义命令
├── tools/             // 自定义工具
└── hooks/             // 自定义 hooks
```

### 9.4 技能开发

```typescript
// src/skills/bundled/ 目录下添加技能
// 技能定义包含：
- prompt: 系统提示词
- tools: 允许使用的工具
- model: 推荐模型
```

### 9.5 自定义 Hooks

```typescript
// 在配置文件中定义 hooks
{
  "hooks": [
    {
      "event": "PreToolUse",
      "command": "node scripts/validate-tool.js",
      "priority": 1
    }
  ]
}
```

### 9.6 特性标志系统

使用 Bun 的 `bun:bundle` 进行编译时死代码消除：

```typescript
import { feature } from 'bun:bundle'

// 仅在生产包中激活特定特性
if (feature('KAIROS')) {
  // 高级助手模式
}

if (feature('COORDINATOR_MODE')) {
  // 多代理协调模式
}

if (feature('VOICE_MODE')) {
  // 语音输入支持
}
```

---

## 十、技术栈

| 技术 | 版本/说明 |
|------|-----------|
| **运行时** | Bun v1.3.5+ |
| **语言** | TypeScript（严格模式） |
| **终端 UI** | React + Ink |
| **状态管理** | Zustand |
| **Schema 验证** | Zod v4 |
| **AI SDK** | @anthropic-ai/sdk |
| **MCP SDK** | @modelcontextprotocol/sdk |
| **CLI 解析** | Commander.js |
| **文件搜索** | ripgrep |
| **工具库** | lodash-es |

---

## 十一、项目结构

```
src/
├── entrypoints/          # 应用入口（cli.tsx, init.ts）
├── main.tsx              # 主应用循环（4,683 行）
├── query.ts              # 查询处理主逻辑（1,729 行）
├── QueryEngine.ts        # 查询引擎核心（1,295 行）
├── Tool.ts               # 工具类型定义（792 行）
├── commands.ts           # 命令注册表（100+ 命令）
│
├── tools/                # 44+ 工具实现
│   ├── BashTool/
│   ├── FileEditTool/
│   ├── AgentTool/
│   └── ...
│
├── commands/             # 103+ 命令实现
│   ├── commit/
│   ├── review/
│   ├── mcp/
│   └── ...
│
├── services/             # 38+ 服务
│   ├── api/              # Anthropic API 客户端
│   ├── mcp/              # MCP 服务器管理
│   ├── tools/            # 工具编排
│   └── ...
│
├── state/                # 状态管理（Zustand + React）
├── hooks/                # 87+ React Hooks
├── components/           # 146+ React 组件
├── utils/                # 298+ 工具函数
├── coordinator/          # 多代理协调
├── tasks/                # 任务系统
├── skills/               # 技能系统
└── plugins/              # 插件系统
```

---

## 十二、最佳实践

### 12.1 权限配置

```json
// 推荐的安全权限配置
{
  "permissionMode": "default",
  "rules": [
    {
      "tool": "BashTool",
      "pattern": "rm -rf /*",
      "action": "deny"
    },
    {
      "tool": "FileWriteTool",
      "path": "~/.ssh/*",
      "action": "deny"
    }
  ]
}
```

### 12.2 性能优化

- 使用 `/compact` 压缩长会话上下文
- 启用 `CLAUDE_CODE_DISABLE_AUTO_MEMORY` 减少内存占用
- 使用 `DISABLE_BACKGROUND_TASKS` 禁用后台任务

### 12.3 安全建议

1. **不要使用 `bypassPermissions` 模式**，除非完全信任
2. **限制文件访问路径**，使用路径白名单
3. **审查 Bash 命令**，特别是涉及系统修改的操作
4. **定期清理会话历史**，避免敏感信息泄露

### 12.4 多代理协作

1. 明确划分子任务边界
2. 使用 `/team` 命令管理代理团队
3. 通过 `SendMessageTool` 进行代理间通信
4. 使用 `WorkflowTool` 编排复杂流程

---

## 十三、总结

Claude Code 是一个功能强大的终端 AI 编程助手，具有以下核心优势：

1. **深度集成**：与 Claude 模型深度集成，支持流式响应和工具调用
2. **可扩展性**：通过 MCP、技能、插件系统轻松扩展
3. **多代理协作**：支持多代理并行工作和任务分配
4. **权限控制**：细粒度的权限系统保障安全
5. **丰富的工具集**：44+ 内置工具覆盖常见开发场景
6. **灵活的配置**：支持环境变量、配置文件、Hooks 等多种配置方式

### 适用场景

- ✅ 代码编写与重构
- ✅ 代码审查与修复
- ✅ 项目脚手架搭建
- ✅ 自动化测试编写
- ✅ 文档生成与维护
- ✅ 多代理协作完成复杂任务
- ✅ 通过 MCP 集成外部服务

### 限制与注意事项

- ⚠️ 需要 Anthropic API 密钥
- ⚠️ 部分内部工具（REPLTool 等）仅限内部使用
- ⚠️ 多代理模式需要合理设计任务边界
- ⚠️ 权限绕过模式存在安全风险

---

*报告生成于 2026-04-01 | 基于 kejun/claude-code 仓库分析*
