# Tool 生态与并发控制详解

## 1. Tool 生态系统

### 1.1 工具分类

Claude Code 支持 40+ 工具，分为以下几类：

```
┌─────────────────────────────────────────────────────────────┐
│                    Tool Ecosystem                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  File Operations (文件操作)                           │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │   │
│  │  │  Read   │ │  Write  │ │  Edit   │ │  Glob   │    │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Search & Analysis (搜索分析)                         │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │   │
│  │  │  Grep   │ │   RG    │ │  Find   │ │  Diff   │    │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Command Execution (命令执行)                         │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │   │
│  │  │  Bash   │ │  PS1    │ │  Node   │ │  Python │    │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Version Control (版本控制)                           │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │   │
│  │  │  Git    │ │  Diff   │ │  Log    │ │ Status  │    │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  MCP Extensions (MCP 扩展工具)                        │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │   │
│  │  │ Custom1 │ │ Custom2 │ │ Custom3 │ │  ...    │    │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 工具定义结构

```javascript
// 工具定义接口
interface ToolDefinition {
  // 基本信息
  name: string;
  description: string;
  aliases?: string[];
  
  // 输入输出
  inputSchema: z.ZodSchema;      // Zod 输入验证
  outputSchema?: z.ZodSchema;    // Zod 输出验证
  
  // 执行方法
  call: (
    input: any,
    context: ToolContext,
    canUseTool: PermissionChecker,
    assistantMessage: AssistantMessage,
    toolUseId: string,
    progressCallback: (progress: ToolProgress) => void
  ) => Promise<ToolResult>;
  
  // 并发控制
  isConcurrencySafe?: (input: any) => boolean;
  
  // 中断行为
  interruptBehavior?: () => "cancel" | "block";
  
  // 验证器
  validateInput?: (input: any, context: ToolContext) => Promise<{
    result: boolean;
    message?: string;
    errorCode?: string;
  }>;
  
  // 用户交互
  requiresUserInteraction?: () => boolean;
  
  // MCP 相关
  isMcp?: boolean;
  mcpServerName?: string;
  mcpToolName?: string;
}
```

### 1.3 MCP 协议集成

```javascript
// MCP 工具发现
async function discoverMcpTools(mcpClients) {
  const tools = new Map();
  
  for (const [clientName, client] of mcpClients) {
    if (client.type !== "connected") continue;
    
    // 获取 MCP 服务器工具列表
    const mcpTools = await client.listTools();
    
    for (const tool of mcpTools) {
      const toolName = `mcp__${clientName}__${tool.name}`;
      
      tools.set(toolName, {
        name: toolName,
        description: tool.description,
        inputSchema: z.object(tool.inputSchema),
        isMcp: true,
        mcpServerName: clientName,
        mcpToolName: tool.name,
        
        // MCP 工具调用
        call: async (input, context) => {
          return await client.callTool(tool.name, input);
        },
        
        // MCP 工具并发安全判断
        isConcurrencySafe: (input) => {
          // 根据工具名判断是否只读
          const readOnlyPatterns = ["get", "list", "search", "read", "find"];
          return readOnlyPatterns.some(p => tool.name.toLowerCase().includes(p));
        }
      });
    }
  }
  
  return tools;
}
```

## 2. 严格并发限流机制

### 2.1 并发限制配置

```javascript
// 位置：cli.js - qpY function

// 默认并发上限
const DEFAULT_MAX_CONCURRENCY = 10;

// 从环境变量读取配置
function qpY() {
  return parseInt(
    process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || "", 
    10
  ) || DEFAULT_MAX_CONCURRENCY;
}

// 并发限制器
class ConcurrencyLimiter {
  constructor(maxConcurrency = qpY()) {
    this.maxConcurrency = maxConcurrency;
    this.running = new Map(); // id -> Promise
    this.queue = [];
  }
  
  async acquire(id, task) {
    // 等待直到有空闲槽位
    while (this.running.size >= this.maxConcurrency) {
      await Promise.race(this.running.values());
    }
    
    // 执行任务
    const promise = task().finally(() => {
      this.running.delete(id);
    });
    
    this.running.set(id, promise);
    return promise;
  }
  
  getStats() {
    return {
      maxConcurrency: this.maxConcurrency,
      runningCount: this.running.size,
      queueLength: this.queue.length,
      availableSlots: this.maxConcurrency - this.running.size
    };
  }
}
```

### 2.2 并发安全工具分类

```javascript
// 工具并发安全分类
const CONCURRENCY_SAFE_TOOLS = {
  // 完全安全（总是可并发）
  ALWAYS_SAFE: [
    "Read",      // 文件读取
    "Glob",      // 文件匹配
    "Grep",      // 文本搜索
    "Rg",        // Ripgrep 搜索
    "Find",      // 文件查找
    "LS",        // 目录列表
    "Diff",      // 差异比较
    "Stat",      // 文件状态
  ],
  
  // 条件安全（取决于输入）
  CONDITIONAL_SAFE: {
    "Bash": (input) => {
      // 只读命令可并发
      const readOnlyCommands = [
        "ls", "cat", "grep", "find", "git status",
        "git diff", "git log", "head", "tail", "wc"
      ];
      const cmd = input.command?.split(/\s+/)[0]?.toLowerCase();
      return readOnlyCommands.some(rc => cmd?.startsWith(rc));
    },
    "Git": (input) => {
      // 只读 Git 命令可并发
      const readOnlyCommands = ["status", "diff", "log", "show", "branch"];
      return readOnlyCommands.some(cmd => input.args?.includes(cmd));
    }
  },
  
  // 从不安全（必须串行）
  NEVER_SAFE: [
    "Write",     // 文件写入
    "Edit",      // 文件编辑
    "MultiEdit", // 多文件编辑
    "NotebookEdit", // Notebook 编辑
  ]
};
```

### 2.3 读 - 验证 - 执行 - 清理管道

```javascript
// 完整执行管道
async function* executeToolPipeline(toolBlock, context) {
  // ========== 阶段 1: 读取 (Read) ==========
  // 解析工具定义
  const toolDef = getToolDefinition(toolBlock.name);
  if (!toolDef) {
    yield { error: `Unknown tool: ${toolBlock.name}` };
    return;
  }
  
  // ========== 阶段 2: 验证 (Validate) ==========
  // Schema 验证
  const parseResult = toolDef.inputSchema.safeParse(toolBlock.input);
  if (!parseResult.success) {
    yield { error: `Input validation failed: ${parseResult.error.message}` };
    return;
  }
  
  // 业务逻辑验证
  if (toolDef.validateInput) {
    const validation = await toolDef.validateInput(parseResult.data, context);
    if (!validation.result) {
      yield { error: validation.message };
      return;
    }
  }
  
  // 路径安全检查
  if (toolDef.name === "Read" || toolDef.name === "Write") {
    const pathCheck = validatePath(parseResult.data.file_path, context);
    if (!pathCheck.allowed) {
      yield { error: `Path not allowed: ${pathCheck.reason}` };
      return;
    }
  }
  
  // ========== 阶段 3: 执行 (Execute) ==========
  // 权限检查
  const permission = await checkPermission(toolDef, parseResult.data, context);
  if (permission.behavior !== "allow") {
    yield { error: `Permission denied: ${permission.message}` };
    return;
  }
  
  // 并发控制
  const isConcurrencySafe = toolDef.isConcurrencySafe?.(parseResult.data) ?? false;
  if (!isConcurrencySafe) {
    // 等待非安全工具槽位
    await waitForNonSafeSlot();
  }
  
  // 执行工具调用
  const result = await toolDef.call(
    parseResult.data,
    context,
    permission,
    (progress) => {
      yield { progress };
    }
  );
  
  // ========== 阶段 4: 清理 (Cleanup) ==========
  // 清理执行状态
  cleanupToolExecution(toolBlock.id);
  
  // 应用上下文修改器
  if (result.contextModifier) {
    context = result.contextModifier(context);
  }
  
  // 返回结果
  yield { result, context };
}
```

## 3. 并发执行策略

### 3.1 并发执行分组

```javascript
// 位置：cli.js - KpY function
function KpY(toolBlocks, context) {
  // 将工具按并发安全性分组
  return toolBlocks.reduce((groups, toolBlock) => {
    const toolDef = getToolDefinition(toolBlock.name);
    if (!toolDef) {
      groups.push({ isConcurrencySafe: false, blocks: [toolBlock] });
      return groups;
    }
    
    // 判断并发安全性
    const inputParseResult = toolDef.inputSchema.safeParse(toolBlock.input);
    const isConcurrencySafe = inputParseResult?.success ? (() => {
      try {
        return Boolean(toolDef.isConcurrencySafe?.(inputParseResult.data));
      } catch {
        return false;
      }
    })() : false;
    
    // 分组
    if (isConcurrencySafe && groups[groups.length - 1]?.isConcurrencySafe) {
      // 添加到当前安全组
      groups[groups.length - 1].blocks.push(toolBlock);
    } else {
      // 创建新组
      groups.push({ isConcurrencySafe, blocks: [toolBlock] });
    }
    
    return groups;
  }, []);
}

// 示例输出：
// [
//   { isConcurrencySafe: true, blocks: [Read1, Read2, Grep1] },
//   { isConcurrencySafe: false, blocks: [Write1] },
//   { isConcurrencySafe: true, blocks: [Read3, Glob1] },
//   { isConcurrencySafe: false, blocks: [Edit1] }
// ]
```

### 3.2 并发执行流程

```javascript
// 位置：cli.js - vN1 function
async function* vN1(toolBlocks, messages, canUseTool, context) {
  // 按并发安全性分组
  const groups = KpY(toolBlocks, context);
  
  for (const { isConcurrencySafe, blocks } of groups) {
    if (isConcurrencySafe) {
      // 并发执行安全工具组
      const contextModifiers = {};
      
      for await (const result of zpY(blocks, messages, canUseTool, context)) {
        if (result.contextModifier) {
          const { toolUseID, modifyContext } = result.contextModifier;
          if (!contextModifiers[toolUseID]) {
            contextModifiers[toolUseID] = [];
          }
          contextModifiers[toolUseID].push(modifyContext);
        }
        yield { message: result.message, newContext: context };
      }
      
      // 应用所有上下文修改器
      for (const block of blocks) {
        const modifiers = contextModifiers[block.id];
        if (!modifiers) continue;
        for (const modifyContext of modifiers) {
          context = modifyContext(context);
        }
      }
      
      yield { newContext: context };
    } else {
      // 串行执行非安全工具
      for await (const result of YpY(blocks, messages, canUseTool, context)) {
        if (result.newContext) {
          context = result.newContext;
        }
        yield { message: result.message, newContext: context };
      }
    }
  }
}
```

### 3.3 并发执行生成器

```javascript
// 位置：cli.js - zpY function (并发执行)
async function* zpY(blocks, messages, canUseTool, context) {
  // 使用 Promise.all 并发执行，限制并发数为 qpY() (默认 10)
  yield* zN1(
    blocks.map(async function*(block) {
      // 设置执行中状态
      context.setInProgressToolUseIDs((ids) => new Set([...ids, block.id]));
      
      // 执行工具
      yield* Rc6(
        block,
        messages.find((m) => m.message.content.some((c) => 
          c.type === "tool_use" && c.id === block.id
        )),
        canUseTool,
        context
      );
      
      // 清理执行状态
      er4(context, block.id);
    }),
    qpY() // 并发上限：10
  );
}

// 位置：cli.js - YpY function (串行执行)
async function* YpY(blocks, messages, canUseTool, context) {
  for (const block of blocks) {
    // 设置执行中状态
    context.setInProgressToolUseIDs((ids) => new Set([...ids, block.id]));
    
    // 执行工具
    for await (const result of Rc6(
      block,
      messages.find((m) => m.message.content.some((c) => 
        c.type === "tool_use" && c.id === block.id
      )),
      canUseTool,
      context
    )) {
      if (result.contextModifier) {
        context = result.contextModifier.modifyContext(context);
      }
      yield { message: result.message, newContext: context };
    }
    
    // 清理执行状态
    er4(context, block.id);
  }
}
```

## 4. 工具执行状态跟踪

### 4.1 执行中工具 ID 跟踪

```javascript
// 位置：cli.js - ToolUseContext
class ToolUseContext {
  constructor() {
    this.inProgressToolUseIDs = new Set();
  }
  
  setInProgressToolUseIDs(updater) {
    this.inProgressToolUseIDs = updater(this.inProgressToolUseIDs);
  }
  
  getInProgressToolUseIDs() {
    return new Set(this.inProgressToolUseIDs);
  }
  
  // 检查工具是否正在执行
  isToolInProgress(toolUseID) {
    return this.inProgressToolUseIDs.has(toolUseID);
  }
  
  // 获取执行中工具数量
  getInProgressCount() {
    return this.inProgressToolUseIDs.size;
  }
}

// 清理函数
function er4(context, toolUseID) {
  context.setInProgressToolUseIDs((ids) => 
    new Set([...ids].filter((id) => id !== toolUseID))
  );
}
```

### 4.2 可中断工具跟踪

```javascript
// 位置：cli.js - pl6.updateInterruptibleState
class ToolUseExecutor {
  updateInterruptibleState() {
    const executingTools = this.tools.filter((t) => t.status === "executing");
    
    // 检查是否所有执行中的工具都可取消
    const allInterruptible = executingTools.every((t) => 
      this.getToolInterruptBehavior(t) === "cancel"
    );
    
    // 更新可中断状态
    this.toolUseContext.setHasInterruptibleToolInProgress?.(
      executingTools.length > 0 && allInterruptible
    );
  }
  
  getToolInterruptBehavior(tool) {
    const toolDef = getToolDefinition(tool.block.name);
    if (!toolDef?.interruptBehavior) {
      return "block"; // 默认阻塞
    }
    try {
      return toolDef.interruptBehavior();
    } catch {
      return "block";
    }
  }
}
```

## 5. 并发控制流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                    Concurrency Control Flow                      │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │   Tool Use Request  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Parse Tool Block  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Get Tool Definition│
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Validate Input     │
                    │  (Zod Schema)       │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
       ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
       │   Invalid   │ │   Valid     │ │   Valid     │
       │   → Error   │ │   (Safe)    │ │   (Unsafe)  │
       └─────────────┘ └──────┬──────┘ └──────┬──────┘
                              │                │
                              ▼                ▼
                    ┌─────────────────────────────┐
                    │    Check Concurrency Limit  │
                    │    (maxConcurrent = 10)     │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
             ┌───────────┐ ┌───────────┐ ┌───────────┐
             │  Slots    │ │  Slots    │ │  Slots    │
             │  < max    │ │  = max    │ │  = max    │
             │  → Execute│ │  (Safe)   │ │  (Unsafe) │
             └───────────┘ └─────┬─────┘ └─────┬─────┘
                                 │             │
                                 ▼             ▼
                          ┌───────────┐ ┌───────────┐
                          │  Wait for │ │  Wait for │
                          │  Safe     │ │  Any      │
                          │  Slot     │ │  Slot     │
                          └─────┬─────┘ └─────┬─────┘
                                │             │
                                └──────┬──────┘
                                       │
                                       ▼
                              ┌─────────────────┐
                              │   Execute Tool  │
                              │   (Rc6 call)    │
                              └────────┬────────┘
                                       │
                                       ▼
                              ┌─────────────────┐
                              │  Update Status  │
                              │  → completed    │
                              └────────┬────────┘
                                       │
                                       ▼
                              ┌─────────────────┐
                              │  Cleanup State  │
                              │  (er4 call)     │
                              └─────────────────┘
```

## 6. 并发性能优化

### 6.1 批量并发执行

```javascript
// 批量执行并发安全工具
async function executeSafeToolsBatch(tools, context) {
  const batchSize = qpY(); // 10
  const results = [];
  
  for (let i = 0; i < tools.length; i += batchSize) {
    const batch = tools.slice(i, i + batchSize);
    const batchResults = await Promise.all(
      batch.map(async (tool) => {
        context.setInProgressToolUseIDs((ids) => new Set([...ids, tool.id]));
        try {
          const result = await executeTool(tool, context);
          return { toolId: tool.id, result, error: null };
        } catch (error) {
          return { toolId: tool.id, result: null, error };
        } finally {
          er4(context, tool.id);
        }
      })
    );
    results.push(...batchResults);
  }
  
  return results;
}
```

### 6.2 优先级队列

```javascript
// 工具执行优先级
const TOOL_PRIORITY = {
  CRITICAL: 0,   // 必须立即执行
  HIGH: 1,       // 高优先级
  NORMAL: 2,     // 正常优先级
  LOW: 3         // 低优先级（可延迟）
};

class PriorityToolQueue {
  constructor() {
    this.queues = {
      [TOOL_PRIORITY.CRITICAL]: [],
      [TOOL_PRIORITY.HIGH]: [],
      [TOOL_PRIORITY.NORMAL]: [],
      [TOOL_PRIORITY.LOW]: []
    };
  }
  
  enqueue(tool, priority = TOOL_PRIORITY.NORMAL) {
    this.queues[priority].push(tool);
  }
  
  dequeue() {
    for (const priority of Object.values(TOOL_PRIORITY)) {
      if (this.queues[priority].length > 0) {
        return this.queues[priority].shift();
      }
    }
    return null;
  }
  
  isEmpty() {
    return Object.values(this.queues).every((q) => q.length === 0);
  }
}
```

## 7. 总结

Claude Code 的工具并发控制系统具有以下特点：

1. **智能分组**: 自动将并发安全工具分组批量执行
2. **严格限流**: 默认并发上限 10，支持环境变量配置
3. **条件安全**: 部分工具（如 Bash）根据输入内容判断是否可并发
4. **优先级队列**: 支持工具执行优先级调度
5. **状态跟踪**: 实时跟踪执行中工具和可中断状态

这套系统在保证执行安全的前提下，最大化了工具执行的并发度。
