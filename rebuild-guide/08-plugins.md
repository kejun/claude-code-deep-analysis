# 第八章：插件系统

## 8.1 插件架构设计

```typescript
// src/plugins/types.ts

export interface Plugin {
  name: string;
  version: string;
  description: string;
  
  // 生命周期
  onEnable?: () => Promise<void>;
  onDisable?: () => Promise<void>;
  
  // 扩展点
  tools?: ToolDefinition[];
  commands?: CommandDefinition[];
  prompts?: PromptExtension[];
}

export interface ToolDefinition {
  name: string;
  description: string;
  handler: (input: Record<string, unknown>) => Promise<string>;
  schema: Record<string, unknown>;
}

export interface CommandDefinition {
  name: string;
  description: string;
  handler: (args: string[]) => Promise<void>;
}

export interface PromptExtension {
  name: string;
  content: string;
  trigger?: string;
}
```

## 8.2 插件管理器

```typescript
// src/plugins/manager.ts

import { Plugin, ToolDefinition, CommandDefinition } from './types.js';
import { ToolRegistry } from '../tools/index.js';

export class PluginManager {
  private plugins: Map<string, Plugin> = new Map();
  private toolRegistry: ToolRegistry;

  constructor(toolRegistry: ToolRegistry) {
    this.toolRegistry = toolRegistry;
  }

  async load(pluginPath: string): Promise<void> {
    const plugin = await import(pluginPath);
    const pluginInstance: Plugin = plugin.default;

    // 验证插件
    if (!pluginInstance.name || !pluginInstance.version) {
      throw new Error('无效插件：缺少 name 或 version');
    }

    // 启用插件
    await pluginInstance.onEnable?.();

    // 注册工具
    if (pluginInstance.tools) {
      for (const tool of pluginInstance.tools) {
        this.toolRegistry.register({
          name: `${pluginInstance.name}:${tool.name}`,
          description: tool.description,
          inputSchema: tool.schema,
          execute: tool.handler,
        });
      }
    }

    this.plugins.set(pluginInstance.name, pluginInstance);
    console.log(`✅ 插件已加载：${pluginInstance.name} v${pluginInstance.version}`);
  }

  async unload(pluginName: string): Promise<void> {
    const plugin = this.plugins.get(pluginName);
    if (!plugin) {
      throw new Error(`插件未找到：${pluginName}`);
    }

    await plugin.onDisable?.();
    this.plugins.delete(pluginName);
    console.log(`❌ 插件已卸载：${pluginName}`);
  }

  list(): Plugin[] {
    return Array.from(this.plugins.values());
  }
}
```

## 8.3 示例插件：Git 增强

```typescript
// plugins/git-enhanced.ts

import { Plugin } from '../src/plugins/types.js';

const gitPlugin: Plugin = {
  name: 'git-enhanced',
  version: '1.0.0',
  description: '增强的 Git 操作插件',

  async onEnable() {
    console.log('Git 增强插件已启用');
  },

  tools: [
    {
      name: 'git_diff',
      description: '显示 Git 差异',
      schema: {
        type: 'object',
        properties: {
          staged: { type: 'boolean', description: '是否只显示暂存的变更' },
        },
      },
      handler: async (input) => {
        const { exec } = await import('child_process');
        const flag = (input.staged as boolean) ? '--cached' : '';
        
        return new Promise((resolve) => {
          exec(`git diff ${flag}`, (err, stdout) => {
            resolve(err ? '错误：' + err.message : stdout || '无变更');
          });
        });
      },
    },
    {
      name: 'git_log',
      description: '显示 Git 提交历史',
      schema: {
        type: 'object',
        properties: {
          limit: { type: 'number', description: '显示数量', default: 10 },
        },
      },
      handler: async (input) => {
        const { exec } = await import('child_process');
        const limit = input.limit || 10;
        
        return new Promise((resolve) => {
          exec(
            `git log --oneline -${limit}`,
            (err, stdout) => {
              resolve(err ? '错误：' + err.message : stdout);
            }
          );
        });
      },
    },
  ],

  commands: [
    {
      name: '/git-status',
      description: '显示当前 Git 状态',
      handler: async () => {
        const { exec } = await import('child_process');
        exec('git status', (err, stdout) => {
          console.log(stdout);
        });
      },
    },
  ],
};

export default gitPlugin;
```

## 8.4 示例插件：项目管理

```typescript
// plugins/project-manager.ts

import { Plugin } from '../src/plugins/types.js';

const projectPlugin: Plugin = {
  name: 'project-manager',
  version: '1.0.0',
  description: '项目管理工具插件',

  tools: [
    {
      name: 'get_project_info',
      description: '获取项目信息',
      schema: {
        type: 'object',
        properties: {},
      },
      handler: async () => {
        const { promises: fs } = await import('fs');
        
        try {
          const packageJson = await fs.readFile('package.json', 'utf-8');
          const pkg = JSON.parse(packageJson);
          
          return `项目名称：${pkg.name}
版本：${pkg.version}
描述：${pkg.description || '无'}
脚本：${Object.keys(pkg.scripts || {}).join(', ')}`;
        } catch {
          return '未找到 package.json';
        }
      },
    },
    {
      name: 'list_dependencies',
      description: '列出项目依赖',
      schema: {
        type: 'object',
        properties: {
          dev: { type: 'boolean', description: '是否包含开发依赖' },
        },
      },
      handler: async (input) => {
        const { promises: fs } = await import('fs');
        
        try {
          const packageJson = await fs.readFile('package.json', 'utf-8');
          const pkg = JSON.parse(packageJson);
          
          let deps: string[] = [];
          if (pkg.dependencies) {
            deps.push(...Object.entries(pkg.dependencies)
              .map(([k, v]) => `${k}@${v}`));
          }
          if ((input.dev as boolean) && pkg.devDependencies) {
            deps.push(...Object.entries(pkg.devDependencies)
              .map(([k, v]) => `${k}@${v} (dev)`));
          }
          
          return deps.join('\n') || '无依赖';
        } catch {
          return '无法读取 package.json';
        }
      },
    },
  ],
};

export default projectPlugin;
```
