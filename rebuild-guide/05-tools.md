# 第五章：工具系统实现

## 5.1 工具注册表

```typescript
// src/tools/index.ts

import { ToolSandbox } from '../security/sandbox.js';
import { registerFileTools } from './file.js';
import { registerShellTools } from './shell.js';
import { registerSearchTools } from './search.js';

export interface Tool {
  name: string;
  description: string;
  inputSchema: Record<string, unknown>;
  execute: (input: Record<string, unknown>) => Promise<string>;
}

export class ToolRegistry {
  private tools: Map<string, Tool> = new Map();
  private sandbox: ToolSandbox;

  constructor(sandbox: ToolSandbox) {
    this.sandbox = sandbox;
  }

  register(tool: Tool): void {
    this.tools.set(tool.name, tool);
  }

  getSchema(): Record<string, unknown>[] {
    return Array.from(this.tools.values()).map(tool => ({
      name: tool.name,
      description: tool.description,
      input_schema: tool.inputSchema,
    }));
  }

  async execute(name: string, input: Record<string, unknown>): Promise<string> {
    const tool = this.tools.get(name);
    if (!tool) {
      throw new Error(`未知工具：${name}`);
    }
    return tool.execute(input);
  }
}

export function registerTools(sandbox: ToolSandbox): ToolRegistry {
  const registry = new ToolRegistry(sandbox);
  
  registerFileTools(registry, sandbox);
  registerShellTools(registry, sandbox);
  registerSearchTools(registry, sandbox);
  
  return registry;
}
```

## 5.2 文件操作工具

```typescript
// src/tools/file.ts

import { ToolRegistry } from './index.js';
import { ToolSandbox } from '../security/sandbox.js';

export function registerFileTools(
  registry: ToolRegistry,
  sandbox: ToolSandbox
): void {
  // 读取文件
  registry.register({
    name: 'read_file',
    description: '读取文件内容',
    inputSchema: {
      type: 'object',
      properties: {
        path: {
          type: 'string',
          description: '文件路径',
        },
      },
      required: ['path'],
    },
    execute: async (input) => {
      const { path } = input as { path: string };
      return await sandbox.readFile(path);
    },
  });

  // 写入文件
  registry.register({
    name: 'write_file',
    description: '写入文件内容（如果文件存在则覆盖）',
    inputSchema: {
      type: 'object',
      properties: {
        path: {
          type: 'string',
          description: '文件路径',
        },
        content: {
          type: 'string',
          description: '文件内容',
        },
      },
      required: ['path', 'content'],
    },
    execute: async (input) => {
      const { path, content } = input as { path: string; content: string };
      await sandbox.writeFile(path, content);
      return `文件已写入：${path}`;
    },
  });

  // 编辑文件（行级编辑）
  registry.register({
    name: 'edit_file',
    description: '编辑文件的特定行',
    inputSchema: {
      type: 'object',
      properties: {
        path: {
          type: 'string',
          description: '文件路径',
        },
        startLine: {
          type: 'number',
          description: '起始行号（从 1 开始）',
        },
        endLine: {
          type: 'number',
          description: '结束行号',
        },
        newContent: {
          type: 'string',
          description: '替换内容',
        },
      },
      required: ['path', 'startLine', 'endLine', 'newContent'],
    },
    execute: async (input) => {
      const { path, startLine, endLine, newContent } = input as {
        path: string;
        startLine: number;
        endLine: number;
        newContent: string;
      };

      const content = await sandbox.readFile(path);
      const lines = content.split('\n');
      
      // 替换指定行
      lines.splice(startLine - 1, endLine - startLine + 1, newContent);
      
      await sandbox.writeFile(path, lines.join('\n'));
      return `已编辑 ${path} 的第 ${startLine}-${endLine} 行`;
    },
  });

  // 列出目录
  registry.register({
    name: 'list_directory',
    description: '列出目录内容',
    inputSchema: {
      type: 'object',
      properties: {
        path: {
          type: 'string',
          description: '目录路径',
        },
      },
      required: ['path'],
    },
    execute: async (input) => {
      const { path } = input as { path: string };
      const { promises: fs } = await import('fs');
      const entries = await fs.readdir(path, { withFileTypes: true });
      
      return entries
        .map(e => `${e.isDirectory() ? '📁' : '📄'} ${e.name}`)
        .join('\n');
    },
  });
}
```

## 5.3 Shell 命令工具

```typescript
// src/tools/shell.ts

import { ToolRegistry } from './index.js';
import { ToolSandbox } from '../security/sandbox.js';

export function registerShellTools(
  registry: ToolRegistry,
  sandbox: ToolSandbox
): void {
  // 执行命令
  registry.register({
    name: 'execute_command',
    description: '执行 shell 命令',
    inputSchema: {
      type: 'object',
      properties: {
        command: {
          type: 'string',
          description: '要执行的命令',
        },
        cwd: {
          type: 'string',
          description: '工作目录',
        },
      },
      required: ['command'],
    },
    execute: async (input) => {
      const { command, cwd = process.cwd() } = input as {
        command: string;
        cwd?: string;
      };
      
      const result = await sandbox.executeCommand(command, cwd);
      
      let output = '';
      if (result.stdout) output += `STDOUT:\n${result.stdout}\n`;
      if (result.stderr) output += `STDERR:\n${result.stderr}\n`;
      output += `Exit Code: ${result.exitCode}`;
      
      return output;
    },
  });

  // 运行测试
  registry.register({
    name: 'run_tests',
    description: '运行项目测试',
    inputSchema: {
      type: 'object',
      properties: {
        testCommand: {
          type: 'string',
          description: '测试命令（默认：npm test）',
        },
        cwd: {
          type: 'string',
          description: '工作目录',
        },
      },
    },
    execute: async (input) => {
      const { testCommand = 'npm test', cwd = process.cwd() } = input as {
        testCommand?: string;
        cwd?: string;
      };
      
      return sandbox.executeCommand(testCommand, cwd)
        .then(r => `测试结果:\n${r.stdout}\n${r.stderr}`);
    },
  });
}
```

## 5.4 代码搜索工具

```typescript
// src/tools/search.ts

import { ToolRegistry } from './index.js';
import { ToolSandbox } from '../security/sandbox.js';

export function registerSearchTools(
  registry: ToolRegistry,
  sandbox: ToolSandbox
): void {
  // 使用 ripgrep 搜索
  registry.register({
    name: 'search_code',
    description: '在代码库中搜索文本（使用 ripgrep）',
    inputSchema: {
      type: 'object',
      properties: {
        pattern: {
          type: 'string',
          description: '搜索模式',
        },
        path: {
          type: 'string',
          description: '搜索路径',
        },
        filePattern: {
          type: 'string',
          description: '文件匹配模式（如 *.ts）',
        },
      },
      required: ['pattern'],
    },
    execute: async (input) => {
      const { pattern, path = '.', filePattern } = input as {
        pattern: string;
        path?: string;
        filePattern?: string;
      };

      let cmd = `rg --color=never --line-number "${pattern}" "${path}"`;
      if (filePattern) {
        cmd += ` --glob "${filePattern}"`;
      }

      return sandbox.executeCommand(cmd, path);
    },
  });

  // 文件搜索
  registry.register({
    name: 'find_files',
    description: '查找文件',
    inputSchema: {
      type: 'object',
      properties: {
        pattern: {
          type: 'string',
          description: '文件名模式',
        },
        path: {
          type: 'string',
          description: '搜索路径',
        },
      },
      required: ['pattern'],
    },
    execute: async (input) => {
      const { pattern, path = '.' } = input as {
        pattern: string;
        path?: string;
      };

      return sandbox.executeCommand(
        `find "${path}" -name "${pattern}" -type f`,
        path
      );
    },
  });

  // 代码库地图（简化版）
  registry.register({
    name: 'codebase_map',
    description: '生成代码库结构概览',
    inputSchema: {
      type: 'object',
      properties: {
        path: {
          type: 'string',
          description: '项目根目录',
        },
        maxDepth: {
          type: 'number',
          description: '最大深度',
        },
      },
    },
    execute: async (input) => {
      const { path = '.', maxDepth = 3 } = input as {
        path?: string;
        maxDepth?: number;
      };

      const cmd = `find "${path}" -type f \\( -name "*.ts" -o -name "*.js" -o -name "*.py" \\) -not -path "*/node_modules/*" -not -path "*/.git/*" | head -100`;
      return sandbox.executeCommand(cmd, path);
    },
  });
}
```
