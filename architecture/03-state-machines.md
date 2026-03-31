# 3. 状态机与可视化调试

## 3.1 6 大核心状态机

### 状态机 1: MCP 服务器连接状态机
```javascript
// 状态定义
type MCPServerState = 
  | "pending"      // 等待连接
  | "connected"    // 已连接
  | "needs-auth"   // 需要认证
  | "failed"       // 连接失败
  | "disabled"     // 已禁用

// 状态转换
switch(P.type){
  case"connected":
    // 设置通知处理器
    P.client.onclose=()=>{ /* 自动重连逻辑 */ }
    P.client.setNotificationHandler(sE6,async()=>{ /* tools/list_changed */ })
    break
  case"needs-auth":
  case"failed":
  case"pending":
  case"disabled":
    break
}
```

**状态转换图**：
```
                    ┌──────────────┐
                    │   pending    │
                    └──────┬───────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
   ┌──────────┐     ┌──────────┐     ┌──────────┐
   │connected │     │needs-auth│     │  failed  │
   └────┬─────┘     └────┬─────┘     └────┬─────┘
        │                │                │
        │ onclose        │ auth           │ retry
        │                │                │
        └────────────────┴────────────────┘
                         │
                         ▼
                   ┌──────────┐
                   │ disabled │
                   └──────────┘
```

### 状态机 2: Tool 执行状态机
```javascript
// Tool 使用状态
type ToolUseState = {
  id: string
  name: string
  input: any
  isResolved: boolean
  isInProgress: boolean
  isError: boolean
  result?: ToolResult
}

// 渲染逻辑
function PgY(A){
  let{content:K,tools:Y,lookups:z,inProgressToolUseIDs:w}=A
  
  // 检查状态
  let J=z.resolvedToolUseIDs.has(K.id)  // 已解决
  let X=z.erroredToolUseIDs.has(K.id)   // 错误
  let P=w.has(K.id)                      // 进行中
  
  // 渲染对应状态
  return q9.default.createElement(m,{key:K.id},
    q9.default.createElement(zY6,{
      shouldAnimate:I&&W,  // 动画
      isUnresolved:B,       // 未解决
      isError:M             // 错误
    })
  )
}
```

### 状态机 3: Agent 任务状态机
```javascript
// Agent 状态
type AgentStatus = 
  | "running"
  | "pending"
  | "completed"
  | "killed"
  | "async_launched"
  | "remote_launched"

function lP(A){
  if(A.status!=="running"&&A.status!=="pending")return!1
  if("isBackgrounded"in A&&A.isBackgrounded===!1)return!1
  return!0  // 是活跃任务
}
```

### 状态机 4: 权限决策状态机
```javascript
// 权限决策
type PermissionDecision = {
  behavior: "allow" | "deny" | "ask"
  message?: string
  decisionReason: {
    type: "permissionPromptTool" | "policy" | "user"
    permissionPromptToolName?: string
    toolResult?: any
  }
}

function PEq(A){
  let q=async(K,Y,z,w,_)=>{
    let $=await GD(K,Y,z,w,_)
    if($.behavior==="allow"||$.behavior==="deny")return $
    
    // 需要用户决策
    let j=new Promise((P)=>{
      O.addEventListener("abort",()=>P("aborted"))
    })
    
    let D=await Promise.race([J,j])
    
    if(D==="aborted")
      return{behavior:"deny",message:"Permission prompt was aborted."}
    
    return UV6(Rr6().parse(s3(M.content[0].text)),A,Y,z)
  }
  return q
}
```

### 状态机 5: 消息压缩/恢复状态机
```javascript
// 压缩边界标记
case"system":
  if(A.subtype==="compact_boundary")
    return U5.createElement(Yr4,null)  // 压缩边界
  if(A.subtype==="microcompact_boundary")
    return null  // 微压缩边界（不显示）

// 压缩摘要
case"user":
  if(A.isCompactSummary)
    return U5.createElement(Hr4,{message:A,screen:D?"transcript":"prompt"})

function Hr4(A){
  let{message:K,screen:Y}=A
  let z=Y==="transcript"
  let $=K.summarizeMetadata
  
  if($)
    return oK.createElement(m,{flexDirection:"column"},
      oK.createElement(T,{bold:!0},"Summarized conversation"),
      oK.createElement(T,{dimColor:!0},
        "Summarized ",$.messagesSummarized," messages"
      )
    )
  
  return oK.createElement(m,{flexDirection:"column"},
    oK.createElement(T,{bold:!0},"Compact summary")
  )
}
```

### 状态机 6: Hook 执行状态机
```javascript
// Hook 事件类型
type HookEvent = 
  | "SessionStart"
  | "PreToolUse"
  | "PostToolUse"
  | "Stop"
  | "SubagentStop"

// Hook 结果
type HookResult = {
  hookCount: number
  hookInfos: Array<{command: string, durationMs: number}>
  hookErrors: string[]
  preventedContinuation: boolean
  stopReason?: string
  totalDurationMs?: number
}

function _gY(A){
  let{message:K}=A
  let{hookCount:_,hookInfos:$,hookErrors:O,
      preventedContinuation:H,stopReason:j}=K
  
  // 渲染 Hook 执行结果
  return k7.createElement(m,{flexDirection:"column"},
    k7.createElement(T,null,
      "Ran ",_," ",K.hookLabel??"stop"," ",
      _===1?"hook":"hooks"
    ),
    O.length>0&&O.map((g,u)=>
      k7.createElement(T,null,
        "⎿  Hook error: ",g
      )
    )
  )
}
```

## 3.2 状态转换图

```
┌─────────────────────────────────────────────────────────────────┐
│                    Claude Code 核心状态机总览                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Session   │───▶│   Agent     │───▶│    Task     │
│   States    │    │   States    │    │   States    │
│             │    │             │    │             │
│ • idle      │    │ • leader    │    │ • pending   │
│ • active    │    │ • teammate  │    │ • running   │
│ • compacted │    │ • worker    │    │ • completed │
│ • summary   │    │ • custom    │    │ • killed    │
└─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │
       ▼                  ▼                  ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    MCP      │    │   Tool      │    │  Permission │
│   States    │    │   States    │    │   States    │
│             │    │             │    │             │
│ • pending   │    │ • pending   │    │ • allow     │
│ • connected │    │ • progress  │    │ • deny      │
│ • needs-auth│    │ • resolved  │    │ • ask       │
│ • failed    │    │ • error     │    │             │
│ • disabled  │    │             │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │
       ▼                  ▼                  ▼
┌─────────────┐    ┌─────────────┐
│   Hook      │    │  Compression│
│   States    │    │   States    │
│             │    │             │
│ • running   │    │ • full      │
│ • completed │    │ • micro     │
│ • error     │    │ • boundary  │
│ • blocked   │    │ • summary   │
└─────────────┘    └─────────────┘
```

## 3.3 导出用于监控面板

### 状态导出接口
```javascript
// MCP 服务器状态导出
case"mcp_status":
  await f6()
  let Z6=await $()
  let S6=Z6.mcp.clients
  let C6=UZ([...Z6.mcp.tools,...c.tools],"name")
  
  let o6=[...S6,...h,...c.clients]
    .filter((K1)=>!d6.has(K1.name))
    .map((K1)=>({
      name:K1.name,
      status:K1.type,
      serverInfo:K1.type==="connected"?K1.serverInfo:void 0,
      error:K1.type==="failed"?K1.error:void 0,
      config:x6,
      scope:K1.config.scope,
      tools:t6
    }))
  
  t(r,{mcpServers:o6})  // 返回状态
```

### 监控数据结构
```javascript
// 完整的状态快照
type MonitorSnapshot = {
  // 会话状态
  session: {
    id: string
    status: "idle" | "active" | "compacted"
    messagesCount: number
    tokensUsed: number
  }
  
  // Agent 状态
  agents: Array<{
    id: string
    type: "leader" | "teammate" | "worker"
    status: "running" | "pending" | "completed" | "killed"
    toolUseCount: number
    tokens: number
  }>
  
  // MCP 状态
  mcpServers: Array<{
    name: string
    status: "connected" | "pending" | "failed" | "disabled" | "needs-auth"
    tools?: Array<{name: string, annotations: any}>
    error?: string
  }>
  
  // Hook 状态
  hooks: {
    lastRun: number
    totalDuration: number
    errors: string[]
  }
}
```

### 实时状态推送
```javascript
// 状态变化通知
onStateChange(C6,d6){
  y(`[bridge:sdk] State change: ${C6}${d6?` — ${d6}`:""}`)
  G.enqueue({
    type:"system",
    subtype:"bridge_state",
    state:C6,
    detail:d6,
    uuid:H0(),
    session_id:d1()
  })
}
```

