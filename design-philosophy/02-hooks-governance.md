# Hooks 可编程治理层深度分析

## 1. 17 个生命周期节点

### 完整 Hook 列表
从 Claude Code 源代码提取的完整 Hook 系统：

```javascript
// hooks 注册表结构
let q = {
  PreToolUse: [],        // 工具使用前
  PostToolUse: [],       // 工具使用后
  PostToolUseFailure: [], // 工具使用失败后
  Notification: [],      // 通知发送时
  UserPromptSubmit: [],  // 用户提示提交时
  SessionStart: [],      // 会话开始时
  SessionEnd: [],        // 会话结束时
  Stop: [],              // 停止时
  SubagentStart: [],     // 子代理启动时
  SubagentStop: [],      // 子代理停止时
  PreCompact: [],        // 上下文压缩前
  PermissionRequest: [], // 权限请求时
  Setup: [],             // 设置时
  TeammateIdle: [],      // 队友空闲时
  TaskCompleted: [],     // 任务完成时
  Elicitation: [],       // 信息收集时
  ElicitationResult: [], // 信息收集结果
  ConfigChange: [],      // 配置变更时
  WorktreeCreate: [],    // 工作树创建时
  WorktreeRemove: []     // 工作树移除时
};
```

### Hook 触发时机详解

#### PreToolUse
- **触发点**：任何工具调用之前
- **用途**：工具调用验证、参数修改、审计日志
- **示例场景**：阻止危险命令、记录工具使用统计

#### PostToolUse / PostToolUseFailure
- **触发点**：工具执行成功/失败后
- **用途**：结果处理、错误恢复、通知发送
- **示例场景**：文件变更通知、失败重试逻辑

#### UserPromptSubmit
- **触发点**：用户提交提示词时
- **用途**：提示词增强、敏感词过滤、上下文注入
- **示例场景**：自动添加项目上下文、安全审查

#### SubagentStart/Stop
- **触发点**：子代理生命周期
- **用途**：资源管理、状态同步、权限传递
- **示例场景**：子代理配置、结果聚合

#### Elicitation / ElicitationResult
- **触发点**：信息收集请求/响应
- **用途**：自定义确认流程、URL 处理
- **示例场景**：OAuth 流程处理、外部服务确认

---

## 2. Shell 钩子强制插入机制

### Shell 快照系统
```javascript
// Shell 配置检测
function bT8(A) {
  // 查找 shell 配置文件
  return A.includes("zsh") ? 
    path.join(homedir, ".zshrc") : 
    path.join(homedir, ".bashrc");
}

// 快照创建流程
async function createShellSnapshot() {
  let q = process.env.SHELL || "bash";
  let config = await readFile(bT8(q));
  
  // 注入 Claude Code 特定配置
  let snapshot = `
    export CLAUDECODE=1
    export GIT_EDITOR=true
    ${config}
    # Claude Code 会话初始化
  `;
  
  // 执行快照获取环境状态
  return execSync(q, ["-c", "-l", snapshot], {
    timeout: 1800000,  // 30 分钟超时
    maxBuffer: 1048576
  });
}
```

### 环境变量继承控制
```javascript
// 环境变量过滤
function oe9() {
  let A = {};
  for (let q of re9) {  // re9 是允许的环境变量白名单
    let K = process.env[q];
    if (K === void 0 || K.startsWith("()")) continue;
    A[q] = K;
  }
  return A;
}

// Windows 特殊处理
let re9 = process.platform === "win32" ? 
  ["APPDATA", "HOMEDRIVE", "HOMEPATH", "LOCALAPPDATA", "PATH", ...] :
  ["HOME", "LOGNAME", "PATH", "SHELL", "TERM", "USER"];
```

### 安全考虑
1. **函数变量过滤**：跳过以 `()` 开头的环境变量（Shellshock 防护）
2. **超时保护**：快照创建有 30 分钟超时限制
3. **缓冲限制**：最大 1MB 输出缓冲

---

## 3. 确定性业务规则和安全治理

### MCP 服务器连接治理
```javascript
// MCP 服务器类型检测
function CO4(A) {
  return !A.type || A.type === "stdio" || A.type === "sdk";
}

// IDE 服务器白名单
let TAY = [
  "mcp__ide__executeCode",
  "mcp__ide__getDiagnostics"
];

// 服务器连接批处理
async function sM1(A, q) {
  let servers = Object.entries(q?.servers ?? (await Pg()).servers);
  
  // 分批连接：本地服务器批量 3 个，远程 20 个
  let localServers = servers.filter(([G, Z]) => CO4(Z));
  let remoteServers = servers.filter(([G, Z]) => !CO4(Z));
  
  await Promise.all([
    SO4(localServers, LV8(), W),      // 批量 3
    SO4(remoteServers, fAY(), W)      // 批量 20
  ]);
}
```

### 权限验证流程
```javascript
// 工具权限检查
async function checkPermissions(A, q) {
  let K = await q.getAppState();
  
  // 检查目录权限策略
  if (IM(Y, z.toolPermissionContext, "read", "deny") !== null)
    return {
      result: false,
      message: "File is in a directory that is denied by your permission settings.",
      errorCode: 1
    };
  
  // 二进制文件检查
  if (ge9.has(extname(Y).slice(1)) && !EX6($))
    return {
      result: false,
      message: "This tool cannot read binary files.",
      errorCode: 4
    };
}
```

### 安全治理层级

#### 1. 策略层 (Policy Settings)
```javascript
// 企业策略配置
function b56() {
  let A = pA("policySettings");
  if (!A?.strictKnownMarketplaces) return null;
  return A.strictKnownMarketplaces;
}

// 市场黑名单
function PQ9() {
  let A = pA("policySettings");
  if (!A?.blockedMarketplaces) return null;
  return A.blockedMarketplaces;
}
```

#### 2. 用户层 (User Settings)
```javascript
// 用户设置加载
function Ug6() {
  let A = {};
  for (let q of mT())  // 遍历设置目录
    for (let K of n44) {  // settings.json, settings.local.json
      let {settings: Y} = it(path.join(q, ".claude", K));
      if (!Y?.enabledPlugins) continue;
      Object.assign(A, Y.enabledPlugins);
    }
  return A;
}
```

#### 3. 项目层 (Project Settings)
```javascript
// 项目设置 (.claude/settings.json)
function Ee(A, q) {
  if (A === "projectSettings")
    return `.claude/${q}`;
}
```

#### 4. 本地层 (Local Settings)
```javascript
// 本地设置 (不提交到版本控制)
n44 = ["settings.json", "settings.local.json"];
```

---

## 4. Hook 配置格式

### hooks.json 结构
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": {"tool": "Bash", "command": "rm*"},
        "hooks": ["confirm-removal"]
      }
    ],
    "PostToolUse": [
      {
        "matcher": {"tool": "Edit"},
        "hooks": ["notify-change"]
      }
    ],
    "UserPromptSubmit": [
      {
        "matcher": {},
        "hooks": ["add-context", "security-scan"]
      }
    ]
  }
}
```

### Matcher 类型
```javascript
// 工具匹配器
{
  "tool": "Bash",           // 工具名称
  "command": "rm*",         // 命令模式
  "serverName": "ide"       // MCP 服务器名称
}

// 通用匹配器
{
  "mode": "insert",         // 编辑模式
  "filePath": "*.ts"        // 文件模式
}
```

---

## 5. Elicitation 确认系统

### URL Elicitation 流程
```javascript
// Elicitation 请求处理
E6Y(A) {
  return A.mode === "url" ? "url" : "form";
}

// Elicitation 响应处理
async function zp6(A, q, K) {
  let Y = q.mode === "url" ? "url" : "form";
  let {elicitationResponse: _, blockingError: $} = 
    await gN8({
      serverName: A,
      message: q.message,
      requestedSchema: q.requestedSchema,
      signal: K,
      mode: Y,
      url: q.url,
      elicitationId: q.elicitationId
    });
  
  if ($) return {action: "decline"};
  if (_) return {action: _.action, content: _.content};
}
```

### Elicitation Hook 集成
```javascript
// Hook 驱动的 Elicitation
function L6Y(A, q, K) {
  return A.findIndex(Y => 
    Y.serverName === q && 
    Y.params.mode === "url" && 
    Y.params.elicitationId === K
  );
}

// 响应处理
async function wp6(A, q, K, Y, z) {
  let {elicitationResultResponse: w, blockingError: _} = 
    await FN8({
      serverName: A,
      action: q.action,
      content: q.content,
      signal: K,
      mode: Y,
      elicitationId: z
    });
  
  if (_) return {action: "decline"};
  return w ? {action: w.action, content: w.content} : q;
}
```

---

## 6. 诊断与调试

### Hook 执行日志
```javascript
// Hook 加载日志
y(`Registered ${K} hooks from ${A.length} plugins`);

// Hook 执行跟踪
$8(A, `Executing headersHelper to get dynamic headers`);
$8(A, `Successfully retrieved ${Object.keys(z).length} headers`);
```

### 错误处理
```javascript
// Hook 加载失败处理
case "hook-load-failed":
  return `Hook load failed: ${A.reason}`;

// 组件加载失败
case "component-load-failed":
  return `${A.component} load failed from ${A.path}: ${A.reason}`;
```

---

## 总结

Hooks 系统提供了：

1. **全面覆盖**：17+ 生命周期节点，覆盖所有关键操作
2. **灵活配置**：JSON 配置 + 插件钩子，支持复杂规则
3. **安全治理**：多层权限验证，企业策略支持
4. **可观测性**：详细日志，错误追踪
5. **扩展性**：插件钩子，自定义确认流程
