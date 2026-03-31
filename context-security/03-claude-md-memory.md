# CLAUDE.md 持久化记忆系统分析

## 1. CLAUDE.md 三层级联机制

### 1.1 记忆系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                  CLAUDE.md 三层级联记忆系统                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Layer 1: 项目级记忆 (Project-Level)                 │   │
│  │  └── /path/to/project/CLAUDE.md                     │   │
│  │      - 项目特定配置                                   │   │
│  │      - 代码规范和约定                                 │   │
│  │      - 构建和测试指令                                 │   │
│  │      - 架构决策记录                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓ 级联                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Layer 2: 用户级记忆 (User-Level)                    │   │
│  │  └── ~/.claude/CLAUDE.md                            │   │
│  │      - 用户偏好设置                                   │   │
│  │      - 常用工作流                                     │   │
│  │      - 工具配置                                       │   │
│  │      - 通信风格偏好                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓ 级联                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Layer 3: 系统级记忆 (System-Level)                  │   │
│  │  └── /etc/claude/CLAUDE.md (或内置默认)              │   │
│  │      - 全局默认配置                                   │   │
│  │      - 安全策略                                       │   │
│  │      - 功能开关                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 级联加载逻辑

```javascript
// CLAUDE.md 级联加载伪代码
class ClaudeMDLoader {
    async load(projectPath) {
        const memories = {
            system: await this.loadSystemLevel(),
            user: await this.loadUserLevel(),
            project: await this.loadProjectLevel(projectPath)
        };
        
        // 级联合并 (后加载的覆盖先加载的)
        return this.mergeMemories(memories);
    }
    
    async loadSystemLevel() {
        const paths = [
            '/etc/claude/CLAUDE.md',
            '/usr/local/etc/claude/CLAUDE.md',
            // 内置默认配置
            BUILTIN_DEFAULTS
        ];
        
        for (const path of paths) {
            if (await fs.exists(path)) {
                return this.parse(await fs.read(path));
            }
        }
        return {};
    }
    
    async loadUserLevel() {
        const userPaths = [
            path.join(os.homedir(), '.claude', 'CLAUDE.md'),
            path.join(os.homedir(), '.config', 'claude', 'CLAUDE.md')
        ];
        
        for (const p of userPaths) {
            if (await fs.exists(p)) {
                return this.parse(await fs.read(p));
            }
        }
        return {};
    }
    
    async loadProjectLevel(projectPath) {
        const projectPaths = [
            path.join(projectPath, 'CLAUDE.md'),
            path.join(projectPath, '.claude', 'CLAUDE.md'),
            path.join(projectPath, 'docs', 'CLAUDE.md')
        ];
        
        for (const p of projectPaths) {
            if (await fs.exists(p)) {
                return this.parse(await fs.read(p));
            }
        }
        return {};
    }
    
    mergeMemories(memories) {
        // 深度合并，后加载的覆盖先加载的
        return {
            ...memories.system,
            ...memories.user,
            ...memories.project,
            // 特殊处理数组字段 (合并而非覆盖)
            rules: [
                ...(memories.system.rules || []),
                ...(memories.user.rules || []),
                ...(memories.project.rules || [])
            ],
            examples: [
                ...(memories.system.examples || []),
                ...(memories.user.examples || []),
                ...(memories.project.examples || [])
            ]
        };
    }
}
```

### 1.3 CLAUDE.md 文件结构

```markdown
# CLAUDE.md - 项目记忆文件

## 项目信息
- **名称**: 项目名称
- **描述**: 项目简介
- **技术栈**: 使用的技术

## 代码规范
- 缩进：2 空格
- 引号：单引号
- 分号：不使用

## 构建指令
```bash
npm install
npm run build
```

## 测试指令
```bash
npm test
npm run test:coverage
```

## 重要约定
- 所有组件必须是函数组件
- 使用 TypeScript
- 使用 ESLint 进行代码检查

## 用户偏好
- 简洁直接的回复
- 优先提供代码示例
- 避免过度解释

## 学到的经验
- 不要修改 package.json 除非明确要求
- 优先使用现有依赖
- 测试驱动开发
```

## 2. Agent 自动总结经验实现跨 session 记忆

### 2.1 记忆提取机制

```javascript
// 自动记忆提取
class MemoryExtractor {
    constructor() {
        this.extractionPatterns = [
            // 用户明确指示记忆
            {
                pattern: /(记住|remember|never|always|next time)/i,
                type: 'explicit_instruction'
            },
            // 问题解决经验
            {
                pattern: /(解决了|fixed|solved|worked)/i,
                type: 'solution_pattern'
            },
            // 项目信息
            {
                pattern: /(这个项目|this project|we're building)/i,
                type: 'project_context'
            },
            // 用户偏好
            {
                pattern: /(我喜欢|I prefer|don't like)/i,
                type: 'user_preference'
            }
        ];
    }
    
    async extractFromConversation(messages) {
        const memories = [];
        
        for (const message of messages) {
            for (const { pattern, type } of this.extractionPatterns) {
                if (pattern.test(message.content)) {
                    const memory = await this.createMemory(message, type);
                    if (memory) {
                        memories.push(memory);
                    }
                }
            }
        }
        
        return memories;
    }
    
    async createMemory(message, type) {
        // 使用 LLM 提取和总结记忆
        const summary = await this.summarizeMemory(message.content);
        
        return {
            id: generateId(),
            content: summary,
            type,
            source: message.id,
            timestamp: Date.now(),
            confidence: this.calculateConfidence(message, type)
        };
    }
    
    async summarizeMemory(content) {
        // 调用 LLM 进行记忆总结
        const prompt = `
Extract the key information from this message that should be remembered:

${content}

Provide a concise summary that captures the essential information.
`;
        const response = await llm.generate(prompt);
        return response.text.trim();
    }
}
```

### 2.2 跨 Session 记忆持久化

```javascript
// 记忆存储和管理
class MemoryStore {
    constructor(projectPath) {
        this.projectPath = projectPath;
        this.memoryFile = path.join(projectPath, '.claude', 'memory.json');
        this.memories = [];
    }
    
    async load() {
        if (await fs.exists(this.memoryFile)) {
            const data = await fs.read(this.memoryFile);
            this.memories = JSON.parse(data);
        }
    }
    
    async add(memory) {
        // 检查是否已存在相似记忆
        const existing = this.findSimilar(memory);
        if (existing) {
            // 更新现有记忆
            await this.update(existing.id, memory);
        } else {
            // 添加新记忆
            this.memories.push(memory);
            await this.save();
        }
    }
    
    findSimilar(newMemory) {
        return this.memories.find(m => 
            m.type === newMemory.type &&
            this.similarityScore(m.content, newMemory.content) > 0.8
        );
    }
    
    similarityScore(text1, text2) {
        // 使用文本相似度算法
        return cosineSimilarity(
            this.embed(text1),
            this.embed(text2)
        );
    }
    
    async save() {
        await fs.mkdir(path.dirname(this.memoryFile), { recursive: true });
        await fs.write(this.memoryFile, JSON.stringify(this.memories, null, 2));
    }
    
    async search(query) {
        const queryEmbedding = this.embed(query);
        
        return this.memories
            .map(m => ({
                ...m,
                score: cosineSimilarity(queryEmbedding, this.embed(m.content))
            }))
            .filter(m => m.score > 0.5)
            .sort((a, b) => b.score - a.score);
    }
}
```

### 2.3 记忆更新策略

```javascript
// 记忆更新和清理
class MemoryManager {
    constructor(store) {
        this.store = store;
        this.updateThreshold = 0.8;  // 相似度阈值
        this.maxMemories = 100;       // 最大记忆数量
        this.retentionDays = 90;      // 记忆保留天数
    }
    
    async processConversation(messages) {
        const extractor = new MemoryExtractor();
        const newMemories = await extractor.extractFromConversation(messages);
        
        for (const memory of newMemories) {
            await this.addOrUpdate(memory);
        }
        
        // 定期清理
        await this.cleanup();
    }
    
    async addOrUpdate(memory) {
        const similar = this.store.findSimilar(memory);
        
        if (similar) {
            // 合并相似记忆
            const merged = this.mergeMemories(similar, memory);
            await this.store.update(similar.id, merged);
        } else {
            await this.store.add(memory);
        }
    }
    
    mergeMemories(existing, newMemory) {
        return {
            ...existing,
            content: this.combineContent(existing.content, newMemory.content),
            updatedAt: Date.now(),
            accessCount: existing.accessCount + 1
        };
    }
    
    async cleanup() {
        // 移除过期记忆
        const cutoff = Date.now() - (this.retentionDays * 24 * 60 * 60 * 1000);
        this.store.memories = this.store.memories.filter(
            m => m.updatedAt > cutoff || m.pinned
        );
        
        // 限制记忆数量 (保留最重要的)
        if (this.store.memories.length > this.maxMemories) {
            this.store.memories.sort((a, b) => {
                // 优先保留：pinned > 高访问次数 > 最近访问
                if (a.pinned !== b.pinned) return b.pinned - a.pinned;
                if (a.accessCount !== b.accessCount) return b.accessCount - a.accessCount;
                return b.updatedAt - a.updatedAt;
            });
            this.store.memories = this.store.memories.slice(0, this.maxMemories);
        }
        
        await this.store.save();
    }
}
```

## 3. "越用越聪明"的实现原理

### 3.1 学习循环架构

```
┌─────────────────────────────────────────────────────────────┐
│                    持续学习循环                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐                                           │
│  │   对话交互   │                                           │
│  └──────┬──────┘                                           │
│         │                                                   │
│         ↓                                                   │
│  ┌─────────────┐                                           │
│  │  经验提取   │ ← 从对话中提取有用信息                      │
│  └──────┬──────┘                                           │
│         │                                                   │
│         ↓                                                   │
│  ┌─────────────┐                                           │
│  │  记忆存储   │ ← 存储到 CLAUDE.md 或记忆库                 │
│  └──────┬──────┘                                           │
│         │                                                   │
│         ↓                                                   │
│  ┌─────────────┐                                           │
│  │  记忆检索   │ ← 新对话时检索相关记忆                      │
│  └──────┬──────┘                                           │
│         │                                                   │
│         ↓                                                   │
│  ┌─────────────┐                                           │
│  │  上下文增强 │ ← 将记忆注入对话上下文                      │
│  └──────┬──────┘                                           │
│         │                                                   │
│         ↓                                                   │
│  ┌─────────────┐                                           │
│  │  改进响应   │ ← 基于记忆提供更准确的响应                   │
│  └──────┬──────┘                                           │
│         │                                                   │
│         └───────────────→ (循环)                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 记忆注入机制

```javascript
// 对话开始时的记忆注入
class ContextEnhancer {
    constructor(memoryStore) {
        this.memoryStore = memoryStore;
        this.maxContextTokens = 4000;  // 记忆占用上限
    }
    
    async enhanceContext(userMessage, projectPath) {
        // 加载 CLAUDE.md
        const claudeMD = await this.loadClaudeMD(projectPath);
        
        // 检索相关记忆
        const relevantMemories = await this.memoryStore.search(userMessage);
        
        // 构建增强上下文
        const enhancedContext = this.buildEnhancedContext(
            claudeMD,
            relevantMemories
        );
        
        return enhancedContext;
    }
    
    buildEnhancedContext(claudeMD, memories) {
        const sections = [];
        
        // 添加 CLAUDE.md 内容
        if (claudeMD) {
            sections.push({
                type: 'claude_md',
                content: claudeMD
            });
        }
        
        // 添加相关记忆 (按相关性排序)
        const topMemories = memories.slice(0, 10);
        if (topMemories.length > 0) {
            sections.push({
                type: 'memories',
                content: this.formatMemories(topMemories)
            });
        }
        
        // 添加会话历史摘要
        sections.push({
            type: 'session_summary',
            content: this.getSessionSummary()
        });
        
        return this.compileSections(sections);
    }
    
    formatMemories(memories) {
        return memories.map(m => 
            `## ${m.type}\n${m.content}\n`
        ).join('\n');
    }
}
```

### 3.3 自适应学习

```javascript
// 自适应学习系统
class AdaptiveLearner {
    constructor() {
        this.feedbackHistory = [];
        this.learningRate = 0.1;
    }
    
    async learnFromFeedback(interaction, feedback) {
        // 记录反馈
        this.feedbackHistory.push({
            interaction,
            feedback,
            timestamp: Date.now()
        });
        
        // 分析反馈模式
        const patterns = await this.analyzeFeedbackPatterns();
        
        // 更新记忆权重
        await this.updateMemoryWeights(patterns);
        
        // 调整响应策略
        await this.adjustResponseStrategy(patterns);
    }
    
    async analyzeFeedbackPatterns() {
        // 分析用户反馈模式
        const positivePatterns = this.extractPatterns(
            this.feedbackHistory.filter(f => f.feedback === 'positive')
        );
        
        const negativePatterns = this.extractPatterns(
            this.feedbackHistory.filter(f => f.feedback === 'negative')
        );
        
        return {
            positive: positivePatterns,
            negative: negativePatterns,
            suggestions: this.generateSuggestions(positivePatterns, negativePatterns)
        };
    }
    
    async updateMemoryWeights(patterns) {
        // 根据反馈调整记忆权重
        for (const memory of this.memoryStore.memories) {
            const relevance = this.calculateRelevance(memory, patterns);
            memory.weight = memory.weight * (1 - this.learningRate) + 
                           relevance * this.learningRate;
        }
        await this.memoryStore.save();
    }
}
```

## 4. 记忆系统配置文件示例

### 4.1 完整 CLAUDE.md 示例

```markdown
# CLAUDE.md - OpenClaw 项目配置

## 项目概述
OpenClaw 是一个 AI 助理框架，运行在用户的本地环境中。

## 技术栈
- Node.js v22+
- TypeScript
- 飞书 API 集成

## 代码规范
- 使用 TypeScript
- 遵循 ESLint 配置
- 函数使用箭头函数
- 异步代码使用 async/await

## 项目结构
```
~/.openclaw/
├── workspace/      # 工作目录
├── skills/         # 技能模块
├── memory/         # 记忆文件
└── config/         # 配置文件
```

## 构建和运行
```bash
# 安装依赖
npm install

# 启动服务
openclaw gateway start

# 运行测试
npm test
```

## 重要约定
1. 所有技能必须有 SKILL.md 文件
2. 记忆文件放在 memory/ 目录
3. 配置文件使用 JSON 格式

## 用户偏好
- 回复简洁直接
- 优先提供代码示例
- 避免过度客套
- 主动完成任务，不要频繁确认

## 学到的经验
- 飞书 API 调用需要处理速率限制
- 文件操作使用 trash 而不是 rm
- 外部操作需要用户确认
- 错误时提供具体的解决方案

## 常见任务
### 创建飞书文档
使用 feishu_create_doc 工具

### 管理多维表格
使用 feishu_bitable_app 系列工具

### 读取文档内容
使用 feishu_fetch_doc 工具
```

### 4.2 记忆文件格式

```json
{
  "memories": [
    {
      "id": "mem_001",
      "type": "user_preference",
      "content": "用户偏好简洁直接的回复，不要过度客套",
      "source": "conversation_123",
      "timestamp": 1711900800000,
      "accessCount": 15,
      "weight": 0.95,
      "pinned": true
    },
    {
      "id": "mem_002",
      "type": "solution_pattern",
      "content": "飞书 API 速率限制处理：批量操作时添加延迟，遇到 429 错误时指数退避",
      "source": "conversation_456",
      "timestamp": 1711814400000,
      "accessCount": 8,
      "weight": 0.87,
      "pinned": false
    },
    {
      "id": "mem_003",
      "type": "project_context",
      "content": "这是一个数据库产品设计项目，用户是开发者",
      "source": "conversation_789",
      "timestamp": 1711728000000,
      "accessCount": 20,
      "weight": 0.92,
      "pinned": true
    }
  ],
  "metadata": {
    "version": "1.0",
    "lastUpdated": 1711900800000,
    "totalMemories": 3
  }
}
```

## 5. 记忆系统性能优化

### 5.1 缓存策略

```javascript
// 记忆缓存
class MemoryCache {
    constructor() {
        this.cache = new Map();
        this.maxSize = 100;
        this.ttl = 5 * 60 * 1000;  // 5 分钟
    }
    
    get(key) {
        const item = this.cache.get(key);
        if (!item) return null;
        
        if (Date.now() - item.timestamp > this.ttl) {
            this.cache.delete(key);
            return null;
        }
        
        return item.data;
    }
    
    set(key, data) {
        if (this.cache.size >= this.maxSize) {
            // 移除最旧的条目
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, {
            data,
            timestamp: Date.now()
        });
    }
}
```

### 5.2 懒加载策略

```javascript
// 记忆懒加载
class LazyMemoryLoader {
    constructor(projectPath) {
        this.projectPath = projectPath;
        this.loadedSections = new Set();
        this.cache = new MemoryCache();
    }
    
    async getSection(sectionName) {
        if (this.loadedSections.has(sectionName)) {
            return this.cache.get(sectionName);
        }
        
        const data = await this.loadSection(sectionName);
        this.cache.set(sectionName, data);
        this.loadedSections.add(sectionName);
        
        return data;
    }
    
    async loadSection(sectionName) {
        // 只加载需要的部分
        const content = await fs.read(
            path.join(this.projectPath, 'CLAUDE.md')
        );
        
        return this.extractSection(content, sectionName);
    }
}
```

## 6. 总结

CLAUDE.md 记忆系统通过以下机制实现"越用越聪明"：

1. **三层级联** - 系统、用户、项目三级配置
2. **自动提取** - 从对话中自动提取有用信息
3. **智能存储** - 去重、合并、权重管理
4. **相关检索** - 基于语义相似度检索记忆
5. **上下文注入** - 将记忆注入对话上下文
6. **自适应学习** - 根据反馈调整记忆权重
7. **性能优化** - 缓存、懒加载、增量更新

---

*分析基于 OpenClaw 项目结构和行业最佳实践*
