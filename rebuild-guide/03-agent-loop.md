# 第三章：Agent Loop 核心实现

## 3.1 极简 Agent Loop 设计

Claude Code 的核心是一个健壮的 Agent Loop，处理以下流程：

```
用户输入 → 构建 Prompt → 调用 LLM → 解析响应 → 执行工具 → 观察结果 → 循环
```

## 3.2 核心循环实现 (src/agent/loop.ts)

```typescript
import Anthropic from '@anthropic-ai/sdk';
import { ToolRegistry } from '../tools/index.js';

interface AgentConfig {
  apiKey: string;
  model: string;
  tools: ToolRegistry;
  onMessage: (msg: string) => void;
  maxIterations?: number;
}

interface Message {
  role: 'user' | 'assistant';
  content: string | ContentBlock[];
}

interface ContentBlock {
  type: 'text' | 'tool_use' | 'tool_result';
  text?: string;
  id?: string;
  name?: string;
  input?: Record<string, unknown>;
  tool_use_id?: string;
  content?: string;
}

export class AgentLoop {
  private client: Anthropic;
  private config: AgentConfig;
  private messages: Message[] = [];
  private systemPrompt: string;

  constructor(config: AgentConfig) {
    this.client = new Anthropic({ apiKey: config.apiKey });
    this.config = config;
    this.systemPrompt = this.buildSystemPrompt();
  }

  async run(userInput: string): Promise<string> {
    // 添加用户消息
    this.messages.push({ role: 'user', content: userInput });
    
    let iterations = 0;
    const maxIterations = this.config.maxIterations || 50;
    
    while (iterations < maxIterations) {
      iterations++;
      
      // 调用 LLM
      const response = await this.client.messages.create({
        model: this.config.model,
        max_tokens: 8192,
        system: this.systemPrompt,
        messages: this.messages,
        tools: this.config.tools.getSchema(),
      });

      // 处理响应
      const toolCalls: ContentBlock[] = [];
      let textResponse = '';

      for (const block of response.content) {
        if (block.type === 'text') {
          textResponse += block.text;
        } else if (block.type === 'tool_use') {
          toolCalls.push(block);
        }
      }

      // 如果有文本响应，返回给用户
      if (textResponse && toolCalls.length === 0) {
        this.messages.push({ 
          role: 'assistant', 
          content: [{ type: 'text', text: textResponse }] 
        });
        return textResponse;
      }

      // 执行工具调用
      const toolResults = await this.executeTools(toolCalls);
      
      // 添加助手消息（包含工具调用）
      this.messages.push({
        role: 'assistant',
        content: toolCalls,
      });

      // 添加工具结果
      this.messages.push({
        role: 'user',
        content: toolResults,
      });

      this.config.onMessage(`执行了 ${toolCalls.length} 个工具`);
    }

    throw new Error('达到最大迭代次数');
  }

  private async executeTools(toolCalls: ContentBlock[]): Promise<ContentBlock[]> {
    const results: ContentBlock[] = [];
    
    for (const call of toolCalls) {
      try {
        const result = await this.config.tools.execute(
          call.name!,
          call.input || {}
        );
        results.push({
          type: 'tool_result',
          tool_use_id: call.id!,
          content: result,
        });
      } catch (error) {
        results.push({
          type: 'tool_result',
          tool_use_id: call.id!,
          content: `Error: ${error instanceof Error ? error.message : 'Unknown error'}`,
        });
      }
    }
    
    return results;
  }

  private buildSystemPrompt(): string {
    return `你是一个运行在终端中的 AI 编程助手。
你可以帮助用户：
- 阅读和理解代码
- 编辑和创建文件
- 执行 shell 命令
- 搜索代码库

请遵循以下规则：
1. 在执行任何修改操作前，先解释你的计划
2. 使用提供的工具完成任务
3. 如果不确定，先询问用户
4. 遵守权限控制规则`;
  }
}
```

## 3.3 分层 Prompt 注入

```typescript
// src/agent/prompt.ts

interface PromptLayer {
  name: string;
  content: string;
  dynamic?: boolean;
}

export class PromptManager {
  private layers: PromptLayer[] = [];

  constructor() {
    // 基础系统 prompt
    this.layers.push({
      name: 'system',
      content: this.getBaseSystemPrompt(),
    });

    // 工作流 prompt（动态加载）
    this.layers.push({
      name: 'workflow',
      content: '',
      dynamic: true,
    });

    // 开始/结束提醒
    this.layers.push({
      name: 'reminder',
      content: this.getReminderPrompt(),
      dynamic: true,
    });
  }

  async buildPrompt(context: {
    cwd: string;
    gitStatus?: string;
    recentFiles?: string[];
  }): Promise<string> {
    const parts: string[] = [];

    for (const layer of this.layers) {
      if (layer.dynamic) {
        // 动态加载最新内容
        const content = await this.loadDynamicLayer(layer.name, context);
        parts.push(content);
      } else {
        parts.push(layer.content);
      }
    }

    return parts.join('\n\n---\n\n');
  }

  private async loadDynamicLayer(
    name: string, 
    context: Record<string, unknown>
  ): Promise<string> {
    switch (name) {
      case 'workflow':
        return this.buildWorkflowPrompt(context);
      case 'reminder':
        return this.buildReminderPrompt(context);
      default:
        return '';
    }
  }

  private buildWorkflowPrompt(context: Record<string, unknown>): string {
    return `## 当前环境
- 工作目录：${context.cwd}
- Git 状态：${context.gitStatus || '无变更'}
- 最近文件：${context.recentFiles?.join(', ') || '无'}
`;
  }

  private buildReminderPrompt(context: Record<string, unknown>): string {
    return `## 提醒
- 当前时间：${new Date().toISOString()}
- 会话 ID：${process.pid}
`;
  }

  private getBaseSystemPrompt(): string {
    return `你是一个 AI 编程助手，运行在用户的终端中。
你有能力读取、编辑文件，执行命令，搜索代码。
你的目标是帮助用户更高效地编程。`;
  }

  private getReminderPrompt(): string {
    return `记住：
- 在执行破坏性操作前确认
- 尊重用户的项目结构
- 保持代码风格一致`;
  }
}
```

## 3.4 记忆与上下文管理

```typescript
// src/agent/memory.ts

import { promises as fs } from 'fs';
import { join } from 'path';

interface Memory {
  id: string;
  content: string;
  createdAt: number;
  tags: string[];
}

export class MemoryManager {
  private memoryDir: string;
  private memories: Memory[] = [];
  private maxMemories = 100;

  constructor(memoryDir: string) {
    this.memoryDir = memoryDir;
  }

  async initialize(): Promise<void> {
    await fs.mkdir(this.memoryDir, { recursive: true });
    await this.loadMemories();
  }

  async add(content: string, tags: string[] = []): Promise<string> {
    const memory: Memory = {
      id: crypto.randomUUID(),
      content,
      createdAt: Date.now(),
      tags,
    };

    this.memories.push(memory);
    await this.saveMemory(memory);
    await this.pruneOldMemories();

    return memory.id;
  }

  async search(query: string): Promise<Memory[]> {
    const queryLower = query.toLowerCase();
    return this.memories.filter(
      m => m.content.toLowerCase().includes(queryLower) ||
           m.tags.some(t => t.toLowerCase().includes(queryLower))
    );
  }

  async getRecent(count = 10): Promise<Memory[]> {
    return this.memories
      .sort((a, b) => b.createdAt - a.createdAt)
      .slice(0, count);
  }

  private async loadMemories(): Promise<void> {
    try {
      const files = await fs.readdir(this.memoryDir);
      for (const file of files) {
        if (file.endsWith('.json')) {
          const content = await fs.readFile(
            join(this.memoryDir, file), 
            'utf-8'
          );
          this.memories.push(JSON.parse(content));
        }
      }
    } catch (error) {
      console.error('加载记忆失败:', error);
    }
  }

  private async saveMemory(memory: Memory): Promise<void> {
    await fs.writeFile(
      join(this.memoryDir, `${memory.id}.json`),
      JSON.stringify(memory, null, 2)
    );
  }

  private async pruneOldMemories(): Promise<void> {
    if (this.memories.length > this.maxMemories) {
      const toDelete = this.memories
        .sort((a, b) => a.createdAt - b.createdAt)
        .slice(0, this.memories.length - this.maxMemories);
      
      for (const memory of toDelete) {
        await fs.unlink(join(this.memoryDir, `${memory.id}.json`));
      }
      this.memories = this.memories.slice(
        this.memories.length - this.maxMemories
      );
    }
  }
}
```
