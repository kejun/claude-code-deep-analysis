# 2. 分层多 Agent 架构

## 2.1 nO 主循环实现位置

主循环位于 cli.js 的核心消息处理部分：

```javascript
// 主消息循环
for await(let r of A.structuredInput){
  // 处理各种消息类型
  if(r.type==="control_request"){
    // 控制请求处理
  }else if(r.type==="user"){
    // 用户输入处理
    IG({mode:"prompt",value:r.message.content,uuid:r.uuid})
    s()  // 触发主循环迭代
  }
}
```

**主循环组件**：
- `A.structuredInput`: 结构化输入异步迭代器
- `s()`: 触发函数，启动下一轮处理
- `IG()`: 输入注入函数

## 2.2 SubAgent 和 Task Agent 分层设计

### Agent 类型定义
```javascript
function dI8(A){
  if(!A?.subagent_type)return
  return h56(A.subagent_type)
}

function UI8(A){
  if(A?.subagent_type&&A.subagent_type!==Fg6.agentType){
    if(A.subagent_type==="worker")return"Agent"
    return A.subagent_type
  }
  return"Agent"
}
```

### 分层架构
```
┌─────────────────────────────────────┐
│         Leader Agent (nO)           │
│  - 主循环控制                        │
│  - 任务分发                          │
│  - 状态协调                          │
└─────────────────────────────────────┘
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
┌────────┐  ┌────────┐  ┌────────┐
│SubAgent│  │SubAgent│  │SubAgent│
│  (in   │  │ (tmux) │  │(remote)│
│process)│  │        │  │        │
└────────┘  └────────┘  └────────┘
    │             │             │
    ▼             ▼             ▼
┌────────┐  ┌────────┐  ┌────────┐
│  Task  │  │  Task  │  │  Task  │
│ Agent  │  │ Agent  │  │ Agent  │
└────────┘  └────────┘  └────────┘
```

### Agent 状态渲染
```javascript
function Nr4(A,q){
  let{shouldAnimate:K,tools:Y}=q
  let z=A.map(({param:J,isResolved:D,isError:X,...})=>{
    // 解析 Agent 配置
    let N,V,v,L,S
    if(f&&Z.success&&Z.data.name){
      N=`@${Z.data.name}`
      V=Mr4(g)?g:void 0
      S=Z.data.description
    }
    return{
      id:J.id,
      agentType:N,
      description:V,
      toolUseCount:W.toolUseCount,
      tokens:W.tokens,
      isResolved:D,
      isAsync:F
    }
  })
  // 渲染 Agent 状态列表
  return I8.createElement(m,{flexDirection:"column"},
    z.map((J,D)=>I8.createElement(Jr4,{
      key:J.id,
      agentType:J.agentType,
      isResolved:J.isResolved,
      isAsync:J.isAsync
    }))
  )
}
```

## 2.3 任务调度、隔离执行、异常恢复

### 任务调度器
```javascript
async function jC({
  agentDefinition:H,
  promptMessages:j,
  toolUseContext:K,
  canUseTool:w,
  isAsync:!1,
  querySource:"agent:custom",
  model:A.model,
  availableTools:K.options.tools
}){
  // 执行 Agent 任务
  for await(let f of jC({...})){
    J.push(f)
    let N=LO([f])
    if(f.type==="assistant"){
      // 处理助手响应
    }
    if(f.type==="user"){
      // 处理用户响应
    }
  }
}
```

### 隔离执行机制
```javascript
// 每个 Agent 有独立的状态存储
let D56=new Map()  // Agent 状态映射
let g=new Map()    // MCP 服务器状态
let E6=new Map()   // OAuth 流状态
let L6=new Map()   // 回调 URL 映射
let h6=new Set()   // 活跃认证集合
let g6=new Map()   // 认证 Promise 映射
```

### 异常恢复机制
```javascript
// 自动重试逻辑
for(let L=1;L<=GN6;L++){  // GN6=5 最大重试次数
  if(mR(P.name)){
    // 服务器被禁用，停止重试
    return
  }
  
  try{
    let B=await uc(P.name,P.config)
    if(B.client.type==="connected"){
      // 重连成功
      return
    }
  }catch(B){
    if(L===GN6){
      // 达到最大重试次数
      return
    }
  }
  
  // 指数退避
  let I=Math.min(BAz*Math.pow(2,L-1),gAz)  // 1s, 2s, 4s, 8s, 16s (max 30s)
  await new Promise((B)=>{
    let h=setTimeout(B,I)
    w.current.set(P.name,h)
  })
}
```

### 超时保护
```javascript
// 5 秒超时保护
if(Z.inflightPromise)
  await Promise.race([
    Z.inflightPromise,
    new Promise((r)=>setTimeout(r,5000))
  ])
```

