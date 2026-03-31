# 状态机与监控详解

## 1. Tool 执行状态机

### 1.1 状态定义

```javascript
// 工具执行状态枚举
const ToolStatus = {
  QUEUED: "queued",       // 已入队，等待执行
  EXECUTING: "executing", // 正在执行
  COMPLETED: "completed", // 执行完成，结果未消费
  YIELDED: "yielded",     // 结果已消费
  ERROR: "error",         // 执行错误
  CANCELLED: "cancelled", // 已取消
  DISCARDED: "discarded"  // 执行器已丢弃
};

// 状态转换表
const STATE_TRANSITIONS = {
  [ToolStatus.QUEUED]: [ToolStatus.EXECUTING, ToolStatus.CANCELLED],
  [ToolStatus.EXECUTING]: [ToolStatus.COMPLETED, ToolStatus.ERROR, ToolStatus.CANCELLED],
  [ToolStatus.COMPLETED]: [ToolStatus.YIELDED],
  [ToolStatus.YIELDED]: [], // 终态
  [ToolStatus.ERROR]: [],   // 终态
  [ToolStatus.CANCELLED]: [], // 终态
  [ToolStatus.DISCARDED]: []  // 终态
};
```

### 1.2 状态机实现

```javascript
// 位置：cli.js - pl6 class (ToolUseExecutor)
class ToolUseExecutor {
  constructor(toolDefinitions, canUseTool, toolUseContext) {
    this.toolDefinitions = toolDefinitions;
    this.canUseTool = canUseTool;
    this.tools = [];           // 工具执行列表
    this.toolUseContext = toolUseContext;
    this.hasErrored = false;   // 全局错误标志
    this.discarded = false;    // 执行器丢弃标志
    this.progressAvailableResolve = null; // 进度更新信号
  }
  
  // 添加工具到执行队列
  addTool(toolBlock, assistantMessage) {
    const toolDef = q5(this.toolDefinitions, toolBlock.name);
    
    if (!toolDef) {
      // 未知工具，直接标记为完成（错误）
      this.tools.push({
        id: toolBlock.id,
        block: toolBlock,
        assistantMessage,
        status: "completed",
        isConcurrencySafe: true,
        pendingProgress: [],
        results: [K8({
          content: [{
            type: "tool_result",
            content: `<tool_use_error>Error: No such tool available: ${toolBlock.name}</tool_use_error>`,
            is_error: true,
            tool_use_id: toolBlock.id
          }],
          toolUseResult: `Error: No such tool available: ${toolBlock.name}`,
          sourceToolAssistantUUID: assistantMessage.uuid
        })]
      });
      return;
    }
    
    // 解析输入并判断并发安全性
    toolBlock.input = kN1(toolDef, toolBlock.input);
    const parseResult = toolDef.inputSchema.safeParse(toolBlock.input);
    const isConcurrencySafe = parseResult?.success ? (() => {
      try {
        return Boolean(toolDef.isConcurrencySafe?.(parseResult.data));
      } catch {
        return false;
      }
    })() : false;
    
    // 添加工具
    this.tools.push({
      id: toolBlock.id,
      block: toolBlock,
      assistantMessage,
      status: "queued",              // 初始状态：queued
      isConcurrencySafe,
      pendingProgress: [],           // 进度更新队列
      results: []                    // 执行结果
    });
    
    // 触发队列处理
    this.processQueue();
  }
  
  // 处理执行队列
  async processQueue() {
    for (const tool of this.tools) {
      if (tool.status !== "queued") continue;
      
      // 检查是否可以执行
      if (this.canExecuteTool(tool.isConcurrencySafe)) {
        await this.executeTool(tool);
      } else if (!tool.isConcurrencySafe) {
        // 非安全工具必须等待
        break;
      }
    }
  }
  
  // 检查是否可以执行工具
  canExecuteTool(isConcurrencySafe) {
    const executingTools = this.tools.filter((t) => t.status === "executing");
    
    // 没有执行中的工具，或当前工具是并发安全的且所有执行中的工具也是安全的
    return executingTools.length === 0 || 
           (isConcurrencySafe && executingTools.every((t) => t.isConcurrencySafe));
  }
  
  // 执行工具
  async executeTool(tool) {
    // 状态转换：queued → executing
    tool.status = "executing";
    
    // 更新执行中工具 ID 集合
    this.toolUseContext.setInProgressToolUseIDs((ids) => new Set([...ids, tool.id]));
    this.updateInterruptibleState();
    
    const results = [];
    const contextModifiers = [];
    
    // 检查中止原因
    const abortReason = this.getAbortReason(tool);
    if (abortReason) {
      // 创建合成错误消息
      results.push(this.createSyntheticErrorMessage(tool.id, abortReason, tool.assistantMessage));
      tool.results = results;
      tool.contextModifiers = contextModifiers;
      // 状态转换：executing → completed
      tool.status = "completed";
      this.updateInterruptibleState();
      return;
    }
    
    // 执行工具调用
    const toolCall = Rc6(tool.block, tool.assistantMessage, this.canUseTool, this.toolUseContext);
    let hasError = false;
    
    for await (const output of toolCall) {
      const abortReason = this.getAbortReason(tool);
      if (abortReason && !hasError) {
        results.push(this.createSyntheticErrorMessage(tool.id, abortReason, tool.assistantMessage));
        break;
      }
      
      // 处理输出消息
      if (output.message) {
        if (output.message.type === "progress") {
          // 进度更新
          tool.pendingProgress.push(output.message);
          // 通知等待者
          if (this.progressAvailableResolve) {
            this.progressAvailableResolve();
            this.progressAvailableResolve = null;
          }
        } else {
          results.push(output.message);
        }
      }
      
      // 检测错误
      if (output.message.type === "user" && 
          Array.isArray(output.message.message.content) && 
          output.message.message.content.some((item) => 
            item.type === "tool_result" && item.is_error === true
          )) {
        this.hasErrored = true;  // 设置全局错误标志
        hasError = true;
      }
      
      // 收集上下文修改器
      if (output.contextModifier) {
        contextModifiers.push(output.contextModifier.modifyContext);
      }
    }
    
    // 保存结果
    tool.results = results;
    tool.contextModifiers = contextModifiers;
    // 状态转换：executing → completed
    tool.status = "completed";
    this.updateInterruptibleState();
    
    // 如果工具不是并发安全的且有上下文修改器，应用修改器
    if (!tool.isConcurrencySafe && contextModifiers.length > 0) {
      for (const modifyContext of contextModifiers) {
        this.toolUseContext = modifyContext(this.toolUseContext);
      }
    }
    
    // 继续处理队列
    this.processQueue();
  }
  
  // 获取中止原因
  getAbortReason(tool) {
    if (this.discarded) return "streaming_fallback";
    
    // 独立错误域：只有非写/编辑工具受兄弟工具错误影响
    if (this.hasErrored && !this.allToolsAreWriteOrEdit()) {
      return "sibling_error";
    }
    
    // 用户中断
    if (this.toolUseContext.abortController.signal.aborted) {
      if (this.toolUseContext.abortController.signal.reason === "interrupt") {
        return this.getToolInterruptBehavior(tool) === "cancel" ? "user_interrupted" : null;
      }
      return "user_interrupted";
    }
    
    return null;
  }
  
  // 检查是否所有工具都是写/编辑操作
  allToolsAreWriteOrEdit() {
    return this.tools.every(({ block: { name } }) => name === "Edit" || name === "Write");
  }
  
  // 获取工具中断行为
  getToolInterruptBehavior(tool) {
    const toolDef = q5(this.toolDefinitions, tool.block.name);
    if (!toolDef?.interruptBehavior) return "block";
    try {
      return toolDef.interruptBehavior();
    } catch {
      return "block";
    }
  }
  
  // 更新可中断状态
  updateInterruptibleState() {
    const executingTools = this.tools.filter((t) => t.status === "executing");
    const allInterruptible = executingTools.every((t) => 
      this.getToolInterruptBehavior(t) === "cancel"
    );
    this.toolUseContext.setHasInterruptibleToolInProgress?.(
      executingTools.length > 0 && allInterruptible
    );
  }
  
  // 创建合成错误消息
  createSyntheticErrorMessage(toolId, reason, assistantMessage) {
    if (reason === "user_interrupted") {
      return K8({
        content: [{
          type: "tool_result",
          content: QT6(YY6),
          is_error: true,
          tool_use_id: toolId
        }],
        toolUseResult: "User rejected tool use",
        sourceToolAssistantUUID: assistantMessage.uuid
      });
    }
    if (reason === "streaming_fallback") {
      return K8({
        content: [{
          type: "tool_result",
          content: "<tool_use_error>Error: Streaming fallback - tool execution discarded</tool_use_error>",
          is_error: true,
          tool_use_id: toolId
        }],
        toolUseResult: "Streaming fallback - tool execution discarded",
        sourceToolAssistantUUID: assistantMessage.uuid
      });
    }
    return K8({
      content: [{
        type: "tool_result",
        content: "<tool_use_error>Sibling tool call errored</tool_use_error>",
        is_error: true,
        tool_use_id: toolId
      }],
      toolUseResult: "Sibling tool call errored",
      sourceToolAssistantUUID: assistantMessage.uuid
    });
  }
}
```

### 1.3 状态转换图

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tool Execution State Machine                  │
└─────────────────────────────────────────────────────────────────┘

                         ┌─────────────┐
                         │   queued    │
                         │ (等待执行)   │
                         └──────┬──────┘
                                │
                                │ processQueue()
                                │ canExecuteTool() = true
                                ▼
                         ┌─────────────┐
                   ┌─────│  executing  │─────┐
                   │     │ (正在执行)   │     │
                   │     └──────┬──────┘     │
                   │            │            │
            progress│     completed/error    │ abort
                   │            │            │
                   │            ▼            │
                   │     ┌─────────────┐     │
                   │     │  completed  │     │
                   │     │ (执行完成)   │     │
                   │     └──────┬──────┘     │
                   │            │            │
                   │            │ getCompletedResults()
                   │            ▼            │
                   │     ┌─────────────┐     │
                   └────►│   yielded   │◄────┘
                         │ (结果已消费) │
                         └─────────────┘

终态 (不可转换):
  - yielded: 结果已消费
  - error: 执行错误
  - cancelled: 已取消
  - discarded: 执行器已丢弃
```

## 2. 状态查询接口

### 2.1 执行器状态查询

```javascript
// 位置：cli.js - pl6 class
class ToolUseExecutor {
  // 检查是否有未完成的工具
  hasUnfinishedTools() {
    return this.tools.some((tool) => tool.status !== "yielded");
  }
  
  // 检查是否有已完成的结果
  hasCompletedResults() {
    return this.tools.some((tool) => tool.status === "completed");
  }
  
  // 检查是否有正在执行的工具
  hasExecutingTools() {
    return this.tools.some((tool) => tool.status === "executing");
  }
  
  // 检查是否有待处理的进度更新
  hasPendingProgress() {
    return this.tools.some((tool) => tool.pendingProgress.length > 0);
  }
  
  // 获取所有工具状态（用于监控）
  getToolStates() {
    return this.tools.map((tool) => ({
      id: tool.id,
      name: tool.block.name,
      status: tool.status,
      isConcurrencySafe: tool.isConcurrencySafe,
      pendingProgressCount: tool.pendingProgress.length,
      resultsCount: tool.results?.length || 0,
      hasError: tool.results?.some((r) => 
        r.content?.some((c) => c.is_error === true)
      )
    }));
  }
  
  // 获取执行统计
  getExecutionStats() {
    const stats = {
      total: this.tools.length,
      byStatus: {},
      concurrencySafe: 0,
      concurrencyUnsafe: 0
    };
    
    for (const tool of this.tools) {
      stats.byStatus[tool.status] = (stats.byStatus[tool.status] || 0) + 1;
      if (tool.isConcurrencySafe) {
        stats.concurrencySafe++;
      } else {
        stats.concurrencyUnsafe++;
      }
    }
    
    return stats;
  }
}
```

### 2.2 结果生成器

```javascript
// 位置：cli.js - pl6.getCompletedResults
class ToolUseExecutor {
  // 获取已完成的结果（生成器）
  *getCompletedResults() {
    if (this.discarded) return;
    
    for (const tool of this.tools) {
      // 先输出所有待处理的进度更新
      while (tool.pendingProgress.length > 0) {
        yield { message: tool.pendingProgress.shift() };
      }
      
      // 跳过已消费的结果
      if (tool.status === "yielded") continue;
      
      // 输出已完成的结果
      if (tool.status === "completed" && tool.results) {
        tool.status = "yielded"; // 状态转换：completed → yielded
        for (const result of tool.results) {
          yield { message: result };
        }
        // 清理执行状态
        csY(this.toolUseContext, tool.id);
      } else if (tool.status === "executing" && !tool.isConcurrencySafe) {
        // 非安全工具执行中时，等待其完成
        break;
      }
    }
  }
  
  // 获取剩余结果（异步生成器）
  async* getRemainingResults() {
    if (this.discarded) return;
    
    while (this.hasUnfinishedTools()) {
      // 处理队列
      await this.processQueue();
      
      // 输出已完成的结果
      for (const result of this.getCompletedResults()) {
        yield result;
      }
      
      // 等待执行中的工具完成
      if (this.hasExecutingTools() && 
          !this.hasCompletedResults() && 
          !this.hasPendingProgress()) {
        
        // 收集所有执行中工具的 Promise
        const executingPromises = this.tools
          .filter((tool) => tool.status === "executing" && tool.promise)
          .map((tool) => tool.promise);
        
        // 创建进度更新 Promise
        const progressPromise = new Promise((resolve) => {
          this.progressAvailableResolve = resolve;
        });
        
        // 等待任一 Promise 完成
        if (executingPromises.length > 0) {
          await Promise.race([...executingPromises, progressPromise]);
        }
      }
    }
    
    // 输出最终结果
    for (const result of this.getCompletedResults()) {
      yield result;
    }
  }
}
```

## 3. 监控数据导出

### 3.1 监控数据结构

```javascript
// 监控数据接口
interface ToolExecutionMetrics {
  // 时间戳
  timestamp: number;
  
  // 执行器状态
  executorState: {
    hasErrored: boolean;
    discarded: boolean;
    hasUnfinishedTools: boolean;
    hasExecutingTools: boolean;
    hasCompletedResults: boolean;
    hasPendingProgress: boolean;
  };
  
  // 统计指标
  metrics: {
    totalTools: number;
    completedTools: number;
    executingTools: number;
    queuedTools: number;
    yieldedTools: number;
    errorTools: number;
    cancelledTools: number;
    concurrencySafeTools: number;
    concurrencyUnsafeTools: number;
  };
  
  // 工具详情
  tools: Array<{
    id: string;
    name: string;
    status: ToolStatus;
    isConcurrencySafe: boolean;
    pendingProgressCount: number;
    resultsCount: number;
    hasError: boolean;
    startTime?: number;
    endTime?: number;
    duration?: number;
  }>;
  
  // 并发统计
  concurrency: {
    maxConcurrent: number;
    currentConcurrent: number;
    availableSlots: number;
  };
}
```

### 3.2 监控导出器实现

```javascript
// 监控数据导出器
class ToolExecutionMonitor {
  constructor(executor, options = {}) {
    this.executor = executor;
    this.options = {
      maxConcurrent: options.maxConcurrent || 10,
      ...options
    };
    this.startTime = Date.now();
    this.toolStartTimes = new Map(); // toolId -> startTime
    this.toolEndTimes = new Map();   // toolId -> endTime
  }
  
  // 记录工具开始时间
  recordToolStart(toolId) {
    if (!this.toolStartTimes.has(toolId)) {
      this.toolStartTimes.set(toolId, Date.now());
    }
  }
  
  // 记录工具结束时间
  recordToolEnd(toolId) {
    if (!this.toolEndTimes.has(toolId)) {
      this.toolEndTimes.set(toolId, Date.now());
    }
  }
  
  // 导出监控数据
  exportMetrics() {
    const toolStates = this.executor.getToolStates();
    const stats = this.executor.getExecutionStats();
    
    // 增强工具状态信息
    const enrichedTools = toolStates.map((tool) => {
      const startTime = this.toolStartTimes.get(tool.id);
      const endTime = this.toolEndTimes.get(tool.id);
      return {
        ...tool,
        startTime,
        endTime,
        duration: endTime && startTime ? endTime - startTime : null
      };
    });
    
    // 计算并发统计
    const executingCount = stats.byStatus.executing || 0;
    
    return {
      timestamp: Date.now(),
      uptime: Date.now() - this.startTime,
      executorState: {
        hasErrored: this.executor.hasErrored,
        discarded: this.executor.discarded,
        hasUnfinishedTools: this.executor.hasUnfinishedTools(),
        hasExecutingTools: this.executor.hasExecutingTools(),
        hasCompletedResults: this.executor.hasCompletedResults(),
        hasPendingProgress: this.executor.hasPendingProgress()
      },
      metrics: {
        totalTools: stats.total,
        completedTools: stats.byStatus.completed || 0,
        executingTools: stats.byStatus.executing || 0,
        queuedTools: stats.byStatus.queued || 0,
        yieldedTools: stats.byStatus.yielded || 0,
        errorTools: enrichedTools.filter((t) => t.hasError).length,
        cancelledTools: stats.byStatus.cancelled || 0,
        concurrencySafeTools: stats.concurrencySafe,
        concurrencyUnsafeTools: stats.concurrencyUnsafe
      },
      tools: enrichedTools,
      concurrency: {
        maxConcurrent: this.options.maxConcurrent,
        currentConcurrent: executingCount,
        availableSlots: this.options.maxConcurrent - executingCount
      }
    };
  }
  
  // 导出为 JSON
  exportToJson() {
    return JSON.stringify(this.exportMetrics(), null, 2);
  }
  
  // 导出为 Prometheus 格式
  exportToPrometheus() {
    const metrics = this.exportMetrics();
    const lines = [];
    
    // 工具状态指标
    lines.push(`# HELP tool_execution_status Tool execution status`);
    lines.push(`# TYPE tool_execution_status gauge`);
    for (const tool of metrics.tools) {
      const statusValue = {
        queued: 0, executing: 1, completed: 2, yielded: 3, error: 4, cancelled: 5
      }[tool.status] || 0;
      lines.push(`tool_execution_status{tool_id="${tool.id}",tool_name="${tool.name}"} ${statusValue}`);
    }
    
    // 并发指标
    lines.push(`# HELP tool_concurrent_executions Current concurrent tool executions`);
    lines.push(`# TYPE tool_concurrent_executions gauge`);
    lines.push(`tool_concurrent_executions ${metrics.concurrency.currentConcurrent}`);
    lines.push(`tool_concurrent_max ${metrics.concurrency.maxConcurrent}`);
    
    // 统计指标
    lines.push(`# HELP tool_execution_total Total tool executions by status`);
    lines.push(`# TYPE tool_execution_total counter`);
    for (const [status, count] of Object.entries(metrics.metrics)) {
      if (status.endsWith('Tools')) {
        const statusName = status.replace('Tools', '');
        lines.push(`tool_execution_total{status="${statusName.toLowerCase()}"} ${count}`);
      }
    }
    
    return lines.join('\n');
  }
}
```

### 3.3 实时监控流

```javascript
// 实时监控流
class ToolExecutionMonitor {
  // 实时监控数据流
  async* monitorStream(intervalMs = 100) {
    while (this.executor.hasUnfinishedTools()) {
      yield this.exportMetrics();
      await new Promise((resolve) => setTimeout(resolve, intervalMs));
    }
    // 最终状态
    yield this.exportMetrics();
  }
  
  // 事件驱动监控
  onToolStateChange(callback) {
    const originalAddTool = this.executor.addTool.bind(this.executor);
    const originalExecuteTool = this.executor.executeTool.bind(this.executor);
    
    this.executor.addTool = async (toolBlock, assistantMessage) => {
      const result = await originalAddTool(toolBlock, assistantMessage);
      this.recordToolStart(toolBlock.id);
      callback('added', this.exportMetrics());
      return result;
    };
    
    this.executor.executeTool = async (tool) => {
      const originalStatus = tool.status;
      const result = await originalExecuteTool(tool);
      
      if (originalStatus !== tool.status) {
        if (tool.status === 'completed' || tool.status === 'error') {
          this.recordToolEnd(tool.id);
        }
        callback('statusChange', {
          toolId: tool.id,
          fromStatus: originalStatus,
          toStatus: tool.status,
          metrics: this.exportMetrics()
        });
      }
      
      return result;
    };
  }
}
```

## 4. 监控面板集成

### 4.1 监控面板数据适配器

```javascript
// 监控面板数据适配器
function adaptForDashboard(metrics) {
  return {
    // 概览
    overview: {
      totalTools: metrics.metrics.totalTools,
      completedTools: metrics.metrics.completedTools,
      executingTools: metrics.metrics.executingTools,
      queuedTools: metrics.metrics.queuedTools,
      errorTools: metrics.metrics.errorTools,
      successRate: metrics.metrics.totalTools > 0 
        ? (metrics.metrics.yieldedTools / metrics.metrics.totalTools * 100).toFixed(1) 
        : 0,
      uptime: formatDuration(metrics.uptime)
    },
    
    // 并发状态
    concurrency: {
      status: metrics.executorState.hasExecutingTools ? "active" : "idle",
      current: metrics.concurrency.currentConcurrent,
      max: metrics.concurrency.maxConcurrent,
      available: metrics.concurrency.availableSlots,
      utilization: (metrics.concurrency.currentConcurrent / metrics.concurrency.maxConcurrent * 100).toFixed(1),
      safeToolsRatio: metrics.metrics.totalTools > 0
        ? (metrics.metrics.concurrencySafeTools / metrics.metrics.totalTools * 100).toFixed(1)
        : 0
    },
    
    // 时间线
    timeline: metrics.tools.map((tool) => ({
      id: tool.id,
      name: tool.name,
      status: tool.status,
      isConcurrencySafe: tool.isConcurrencySafe,
      hasError: tool.hasError,
      duration: tool.duration ? formatDuration(tool.duration) : null,
      startTime: tool.startTime ? new Date(tool.startTime).toISOString() : null,
      endTime: tool.endTime ? new Date(tool.endTime).toISOString() : null
    })),
    
    // 错误列表
    errors: metrics.tools
      .filter((tool) => tool.hasError)
      .map((tool) => ({
        toolId: tool.id,
        toolName: tool.name,
        status: tool.status,
        timestamp: tool.endTime ? new Date(tool.endTime).toISOString() : null
      })),
    
    // 执行器状态
    executorState: {
      hasErrored: metrics.executorState.hasErrored,
      discarded: metrics.executorState.discarded,
      hasUnfinishedTools: metrics.executorState.hasUnfinishedTools,
      hasPendingProgress: metrics.executorState.hasPendingProgress
    }
  };
}

// 格式化持续时间
function formatDuration(ms) {
  if (ms < 1000) return `${ms}ms`;
  if (ms < 60000) return `${(ms / 1000).toFixed(1)}s`;
  return `${Math.floor(ms / 60000)}m${Math.floor((ms % 60000) / 1000)}s`;
}
```

### 4.2 WebSocket 实时推送

```javascript
// WebSocket 监控推送
class MonitoringWebSocket {
  constructor(executor, wss) {
    this.executor = executor;
    this.wss = wss;
    this.monitor = new ToolExecutionMonitor(executor);
    this.clients = new Set();
    
    this.setupEventHandlers();
    this.startMonitoring();
  }
  
  setupEventHandlers() {
    this.wss.on('connection', (ws) => {
      this.clients.add(ws);
      
      // 发送当前状态
      ws.send(JSON.stringify({
        type: 'initial',
        data: this.monitor.exportMetrics()
      }));
      
      ws.on('close', () => {
        this.clients.delete(ws);
      });
    });
  }
  
  async startMonitoring() {
    for await (const metrics of this.monitor.monitorStream(100)) {
      const dashboardData = adaptForDashboard(metrics);
      
      // 广播给所有客户端
      for (const client of this.clients) {
        if (client.readyState === 1) { // WebSocket.OPEN
          client.send(JSON.stringify({
            type: 'update',
            data: dashboardData
          }));
        }
      }
    }
  }
}
```

### 4.3 REST API 端点

```javascript
// REST API 监控端点
function createMonitoringApi(executor, app) {
  const monitor = new ToolExecutionMonitor(executor);
  
  // 获取当前监控数据
  app.get('/api/monitoring/metrics', (req, res) => {
    res.json(monitor.exportMetrics());
  });
  
  // 获取仪表板数据
  app.get('/api/monitoring/dashboard', (req, res) => {
    const metrics = monitor.exportMetrics();
    res.json(adaptForDashboard(metrics));
  });
  
  // 获取 Prometheus 格式指标
  app.get('/api/monitoring/prometheus', (req, res) => {
    res.type('text/plain');
    res.send(monitor.exportToPrometheus());
  });
  
  // 获取工具详情
  app.get('/api/monitoring/tools/:toolId', (req, res) => {
    const metrics = monitor.exportMetrics();
    const tool = metrics.tools.find((t) => t.id === req.params.toolId);
    
    if (!tool) {
      return res.status(404).json({ error: 'Tool not found' });
    }
    
    res.json(tool);
  });
  
  // 获取执行历史
  app.get('/api/monitoring/history', (req, res) => {
    const metrics = monitor.exportMetrics();
    res.json({
      tools: metrics.tools.filter((t) => t.status === 'yielded' || t.status === 'error'),
      summary: metrics.metrics
    });
  });
}
```

## 5. 监控面板示例

### 5.1 仪表板布局

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tool Execution Dashboard                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   Total Tools   │  │    Executing    │  │   Success Rate  │  │
│  │       42        │  │        3        │  │      95.2%      │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Concurrency Status                      │  │
│  │  ████████░░░░░░░░░░░░  3/10 (30%)                         │  │
│  │  Safe Tools: 85% | Unsafe Tools: 15%                      │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                      Tool Timeline                         │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ Read    ████████████████████ ✓                      │  │  │
│  │  │ Write   ██████████████████████████ ✓                │  │  │
│  │  │ Grep    ████████████ ✓                              │  │  │
│  │  │ Bash    ██████████████████████████████████ ✓        │  │  │
│  │  │ Edit    ████████ ⏳                                  │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                        Errors                              │  │
│  │  No errors reported                                        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 告警规则

```javascript
// 监控告警规则
const ALERT_RULES = {
  // 高错误率告警
  highErrorRate: {
    condition: (metrics) => {
      const errorRate = metrics.metrics.errorTools / metrics.metrics.totalTools;
      return errorRate > 0.1; // 错误率超过 10%
    },
    severity: 'warning',
    message: 'High tool error rate detected'
  },
  
  // 并发饱和告警
  concurrencySaturation: {
    condition: (metrics) => {
      return metrics.concurrency.currentConcurrent >= metrics.concurrency.maxConcurrent;
    },
    severity: 'info',
    message: 'Concurrency limit reached'
  },
  
  // 长时间执行告警
  longRunningTool: {
    condition: (metrics) => {
      const now = Date.now();
      return metrics.tools.some((tool) => {
        if (tool.status !== 'executing' || !tool.startTime) return false;
        return now - tool.startTime > 60000; // 超过 60 秒
      });
    },
    severity: 'warning',
    message: 'Tool execution taking too long'
  },
  
  // 执行器错误告警
  executorError: {
    condition: (metrics) => {
      return metrics.executorState.hasErrored;
    },
    severity: 'critical',
    message: 'Tool executor encountered an error'
  }
};

// 检查告警
function checkAlerts(metrics) {
  const alerts = [];
  for (const [name, rule] of Object.entries(ALERT_RULES)) {
    if (rule.condition(metrics)) {
      alerts.push({
        name,
        severity: rule.severity,
        message: rule.message,
        timestamp: Date.now()
      });
    }
  }
  return alerts;
}
```

## 6. 总结

Claude Code 的工具执行状态机提供了完整的状态跟踪和监控能力：

1. **状态机驱动**: queued→executing→completed→yielded 的清晰状态转换
2. **独立错误域**: 工具错误不会级联传播
3. **实时监控**: 支持 WebSocket 和 REST API 两种监控方式
4. **Prometheus 集成**: 导出标准 Prometheus 格式指标
5. **告警系统**: 支持自定义告警规则

这套监控系统可以帮助开发者实时了解工具执行情况，快速定位问题。
