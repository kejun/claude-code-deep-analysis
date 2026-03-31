# Claude Code 核心架构分析

## 1. 实时 Steering 与消息队列

### 1.1 h2A 双缓冲异步队列实现

在 cli.js 中搜索到的关键模式：
- `h2A` 出现 2 次 - 可能是内部队列标识符
- `asyncIterator` 出现 61 次 - 异步迭代器模式
- `mainLoop` 出现 88 次 - 主循环实现

#### 双缓冲机制分析

从代码片段中可以看到 React 的 `w6` (useMemoCache) 模式被大量使用：
```javascript
let q=w6(14)  // 分配 14 个缓存槽位
if(q[0]!==Y||q[1]!==z){
  // 仅当依赖变化时重新计算
  O=Z3.createElement(...)
  q[0]=Y,q[1]=z,q[2]=O
} else O=q[2]
```

这是一种双缓冲/多缓冲模式：
1. **读缓冲**: 当前渲染使用的数据
2. **写缓冲**: 正在接收的新消息
3. **交换机制**: 通过引用比较 (`!==`) 触发缓冲交换

#### 异步队列实现

```javascript
async function*zN1(A,q=1/0){
  let K=(w)=>{
    let _=w.next().then(({done:$,value:O})=>({
      done:$,value:O,generator:w,promise:_
    }))
    return _
  },Y=[...A],z=new Set
  
  while(z.size<q&&Y.length>0){
    let w=Y.shift()
    z.add(K(w))
  }
  
  while(z.size>0){
    let{done:w,value:_,generator:$,promise:O}=await Promise.race(z)
    if(z.delete(O),!w){
      if(z.add(K($)),_!==void 0)yield _
    }else if(Y.length>0){
      let H=Y.shift()
      z.add(K(H))
    }
  }
}
```

这是一个**并发限制生成器**：
- 同时运行最多 `q` 个异步迭代器
- 使用 `Promise.race` 实现非阻塞等待
- 自动补充新的迭代器到池中

### 1.2 Promise 迭代器模式

核心模式：
```javascript
async function vr4(A){
  let q
  do q=await A.next()
  while(!q.done)
  return q.value
}

async function*wN1(A){
  let q=[]
  for await(let K of A)q.push(K)
  return q
}
```

**关键特性**：
1. **惰性求值**: 消息按需处理，避免内存爆炸
2. **背压控制**: 通过生成器的 `yield` 自然实现
3. **组合性**: 多个异步源可合并为单一迭代器

### 1.3 避免 Agent 阻塞机制

#### 消息分离处理
```javascript
// 控制消息与内容消息分离
if(r.type==="control_request"){
  // 立即处理控制请求
  if(r.request.subtype==="interrupt"){
    if(W)W.abort()
    Z.abortController?.abort()
  }
  continue
}
```

#### 超时与竞态处理
```javascript
if(Z.inflightPromise)
  await Promise.race([
    Z.inflightPromise,
    new Promise((r)=>setTimeout(r,5000))
  ])
```

#### 非阻塞 UI 更新
```javascript
let W=()=>{
  z({
    jsx:mf6(D,{tools:K.options.tools,verbose:!1}),
    shouldHidePromptInput:!1,
    shouldContinueAnimation:!0,
    showSpinner:!0
  })
}
```

