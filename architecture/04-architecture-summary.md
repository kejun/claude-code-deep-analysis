# Claude Code 架构总结

## 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Claude Code 系统架构                             │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                            用户界面层 (UI Layer)                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │ React Ink   │  │ State Hooks │  │ Memo Cache  │  │ Event Bus   │    │
│  │ (终端渲染)   │  │ (状态管理)   │  │ (双缓冲)     │  │ (事件分发)   │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          核心控制层 (Core Control)                       │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    主循环 (Main Loop / nO)                       │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │    │
│  │  │ Input       │  │ Message     │  │ State       │              │    │
│  │  │ Processor   │  │ Router      │  │ Manager     │              │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │ Permission  │  │ Tool        │  │ Hook        │  │ MCP         │    │
│  │ Manager     │  │ Executor    │  │ System      │  │ Manager     │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Agent 执行层 (Agent Execution)                   │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Leader Agent (主 Agent)                        │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │    │
│  │  │ Task        │  │ SubAgent    │  │ Context     │              │    │
│  │  │ Scheduler   │  │ Spawner     │  │ Manager     │              │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                      │
│  │ SubAgent    │  │ SubAgent    │  │ SubAgent    │  ...                │
│  │ (in-process)│  │ (tmux)      │  │ (remote)    │                      │
│  └─────────────┘  └─────────────┘  └─────────────┘                      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          工具执行层 (Tool Execution)                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │ Bash        │  │ Read        │  │ Edit        │  │ Write       │    │
│  │ Tool        │  │ Tool        │  │ Tool        │  │ Tool        │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │ Glob        │  │ Grep        │  │ WebFetch    │  │ MultiEdit   │    │
│  │ Tool        │  │ Tool        │  │ Tool        │  │ Tool        │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         外部服务层 (External Services)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │ MCP Servers │  │ Anthropic   │  │ Git         │  │ Web APIs    │    │
│  │ (stdio/sse) │  │ API         │  │ Repos       │  │             │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

## 关键设计模式

### 1. 响应式状态管理
```javascript
// 使用 React Hooks 管理状态
let [O,H]=vC.default.useState(_)
let [j,J]=vC.default.useState(H)
let [D,X]=vC.default.useState(!1)

// 状态变化自动触发 UI 更新
vC.default.useEffect(()=>{
  // 副作用处理
},[依赖数组])
```

### 2. 异步迭代器模式
```javascript
// 统一的异步处理接口
for await(let r of A.structuredInput){
  // 处理消息
}

// 生成器实现惰性求值
async function*zN1(A,q=1/0){
  while(z.size>0){
    let{done:w,value:_}=await Promise.race(z)
    if(!w)yield _
  }
}
```

### 3. 命令查询责任分离 (CQRS)
```javascript
// 命令 (写操作)
IG({mode:"prompt",value:r.message.content,uuid:r.uuid})

// 查询 (读操作)
let K=T1((w)=>w.tasks)  // 从状态树读取
```

### 4. 事件溯源
```javascript
// 所有状态变化都通过事件记录
G.enqueue({
  type:"control_response",
  response:{subtype:"success",request_id:y6.request_id}
})

// 支持回放和调试
if(j.replayUserMessages)
  G.enqueue(r)
```

## 性能优化策略

### 1. 双缓冲渲染
```javascript
let q=w6(14)  // 14 个缓存槽位
if(q[0]!==Y){
  // 仅当数据变化时重新渲染
  O=createElement(...)
  q[0]=Y,q[1]=O
}else O=q[1]
```

### 2. 虚拟滚动
```javascript
function F16({totalItems:A,maxVisible:q=5,selectedIndex:K=0}){
  // 只渲染可见项
  let w=hE.useMemo(()=>{
    if(K<Z)return z.current=K
    if(K>=Z+q)return z.current=K-q+1
    return z.current
  },[K,q,A])
  
  return{
    getVisibleItems:(Z)=>Z.slice(_,$),
    needsPagination:A>q
  }
}
```

### 3. 并发限制
```javascript
// 限制同时运行的迭代器数量
async function*zN1(A,q=1/0){
  while(z.size<q&&Y.length>0)
    z.add(K(Y.shift()))
  
  while(z.size>0){
    let{value:_}=await Promise.race(z)
    if(_!==void 0)yield _
  }
}
```

### 4. 指数退避重试
```javascript
let I=Math.min(BAz*Math.pow(2,L-1),gAz)
// 1s → 2s → 4s → 8s → 16s (max 30s)
await new Promise((B)=>setTimeout(B,I))
```

## 代码引用索引

| 组件 | 位置 | 行数 |
|------|------|------|
| 主循环 | cli.js | ~12547 |
| MCP 管理器 | cli.js | ~12826 |
| Agent 渲染 | cli.js | ~Nr4 函数 |
| 状态机 | cli.js | 多处 |
| 权限管理 | cli.js | ~PEq 函数 |
| Hook 系统 | cli.js | ~_gY 函数 |
| 消息队列 | cli.js | ~zN1 函数 |

## 监控面板集成建议

### 1. 状态导出 API
```javascript
// 添加状态导出端点
app.get('/api/status',async(req,res)=>{
  let snapshot=await captureStateSnapshot()
  res.json(snapshot)
})
```

### 2. 实时事件流
```javascript
// WebSocket 推送状态变化
ws.on('state_change',(data)=>{
  broadcast({type:'state_update',payload:data})
})
```

### 3. 指标收集
```javascript
// 关键指标
metrics={
  session:{duration,tokens,messages},
  agents:{count,active,completed},
  tools:{executions,errors,latency},
  mcp:{servers,connections,errors}
}
```

