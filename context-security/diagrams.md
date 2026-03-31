# Claude Code 系统流程图

## 1. 上下文压缩流程图

```mermaid
flowchart TD
    A[新消息到达] --> B[计算当前 Token 数]
    B --> C{使用率 >= 92%?}
    C -->|是 | D[触发压缩]
    C -->|否 | E[正常处理]
    
    D --> F[识别可压缩区域]
    F --> G{压缩级别选择}
    
    G -->|轻度 | H[移除空白和格式]
    G -->|中度 | I[摘要长文本块]
    G -->|重度 | J[摘要早期对话]
    
    H --> K[执行压缩]
    I --> K
    J --> K
    
    K --> L{Token 数 < 限制？}
    L -->|否 | G
    L -->|是 | M[验证压缩质量]
    M --> N[更新上下文]
    N --> E
    
    E --> O[发送给 LLM]
```

## 2. 6 层安全验证流程图

```mermaid
flowchart TD
    A[用户输入] --> B[Layer 1: 输入验证]
    B --> C{验证通过？}
    C -->|否 | Z[拒绝并记录]
    C -->|是 | D[Layer 2: 意图验证]
    
    D --> E{危险操作？}
    E -->|是 | F[请求用户确认]
    F --> G{用户确认？}
    G -->|否 | Z
    G -->|是 | H[Layer 3: 工具验证]
    E -->|否 | H
    
    H --> I{工具合法？}
    I -->|否 | Z
    I -->|是 | J[Layer 4: 执行前检查]
    
    J --> K{权限允许？}
    K -->|否 | Z
    K -->|是 | L[Layer 5: 沙箱执行]
    
    L --> M{执行成功？}
    M -->|否 | N[捕获异常]
    N --> O[错误处理]
    M -->|是 | P[Layer 6: 输出过滤]
    
    P --> Q[返回安全结果]
```

## 3. CLAUDE.md 级联加载流程图

```mermaid
flowchart TD
    A[会话开始] --> B[加载系统级 CLAUDE.md]
    B --> C{存在？}
    C -->|是 | D[解析系统配置]
    C -->|否 | E[使用内置默认]
    
    D --> F[加载用户级 CLAUDE.md]
    E --> F
    
    F --> G{存在？}
    G -->|是 | H[解析用户配置]
    G -->|否 | I[加载项目级 CLAUDE.md]
    H --> I
    
    I --> J{存在？}
    J -->|是 | K[解析项目配置]
    J -->|否 | L[合并配置]
    K --> L
    
    L --> M[级联合并]
    M --> N[系统 ← 用户 ← 项目]
    N --> O[最终配置]
    O --> P[注入对话上下文]
```

## 4. 记忆系统学习循环流程图

```mermaid
flowchart LR
    A[对话交互] --> B[经验提取]
    B --> C{有价值？}
    C -->|否 | A
    C -->|是 | D[记忆存储]
    
    D --> E{相似记忆存在？}
    E -->|是 | F[合并更新]
    E -->|否 | G[添加新记忆]
    
    F --> H[记忆库]
    G --> H
    
    H --> I[新对话开始]
    I --> J[记忆检索]
    J --> K[相关记忆]
    
    K --> L[上下文增强]
    L --> M[改进响应]
    M --> A
    
    H --> N[定期清理]
    N --> O[移除过期记忆]
    O --> H
```

## 5. 沙箱执行架构图

```mermaid
flowchart TB
    subgraph Main["主进程"]
        A[用户界面]
        B[命令解析]
        C[安全验证]
    end
    
    subgraph Sandbox["沙箱进程"]
        D[工具执行环境]
        E[受限文件系统]
        F[受限网络访问]
        G[资源限制]
    end
    
    A --> B
    B --> C
    C -->|IPC| D
    D --> E
    D --> F
    D --> G
    
    E --> H[执行结果]
    F --> H
    G --> H
    
    H -->|IPC| C
    C --> I[输出过滤]
    I --> A
```

## 6. 完整系统交互流程图

```mermaid
flowchart TD
    subgraph Input["输入处理"]
        A[用户输入]
        B[输入验证]
        C[意图识别]
    end
    
    subgraph Security["安全层"]
        D[工具验证]
        E[权限检查]
        F[沙箱准备]
    end
    
    subgraph Context["上下文管理"]
        G[加载 CLAUDE.md]
        H[检索记忆]
        I[上下文构建]
    end
    
    subgraph Execution["执行层"]
        J[沙箱执行]
        K[结果收集]
        L[输出过滤]
    end
    
    subgraph Memory["记忆系统"]
        M[经验提取]
        N[记忆存储]
        O[记忆更新]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    
    G --> I
    H --> I
    I --> J
    
    F --> J
    J --> K
    K --> L
    
    L --> A
    L --> M
    M --> N
    N --> O
    O --> H
```

## 7. Token 管理状态机

```mermaid
stateDiagram-v2
    [*] --> Normal: 会话开始
    Normal --> Monitoring: 发送消息
    Monitoring --> Normal: 使用率 < 80%
    Monitoring --> Warning: 80% <= 使用率 < 92%
    Warning --> Normal: 压缩后 < 80%
    Warning --> Compressing: 使用率 >= 92%
    Compressing --> Warning: 轻度压缩
    Compressing --> Normal: 中度压缩
    Compressing --> Error: 压缩失败
    Error --> Normal: 错误处理完成
    Normal --> [*]: 会话结束
```

## 8. 记忆权重更新流程图

```mermaid
flowchart TD
    A[用户反馈] --> B{反馈类型}
    
    B -->|正面 | C[增加相关记忆权重]
    B -->|负面 | D[降低相关记忆权重]
    B -->|中性 | E[记录但不调整]
    
    C --> F[权重 = w * 0.9 + 1 * 0.1]
    D --> G[权重 = w * 0.9 + 0 * 0.1]
    E --> H[结束]
    
    F --> I{权重 > 阈值？}
    I -->|是 | J[标记为重要]
    I -->|否 | H
    
    J --> K{权重 < 最低？}
    K -->|是 | L[标记为删除候选]
    K -->|否 | H
    
    L --> M[定期清理]
    M --> N[从记忆库移除]
```

---

*所有流程图使用 Mermaid 语法，可在支持 Mermaid 的编辑器中渲染*
