# 第四章：权限控制与安全

## 4.1 三种权限模式

Claude Code 实现了三种权限模式，从宽松到严格：

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| `default` | 读取自动允许，写入/执行需确认 | 日常开发 |
| `bypassPermissions` | 所有操作自动允许 | 可信环境/CI |
| `dangerouslyDisableSecurity` | 无限制（不推荐） | 沙箱环境 |

## 4.2 权限管理器实现

```typescript
// src/security/permissions.ts

export type PermissionMode = 
  | 'default'
  | 'bypassPermissions'
  | 'dangerouslyDisableSecurity';

export type ToolPermission = 
  | 'read'
  | 'write'
  | 'execute'
  | 'network';

interface PermissionRequest {
  tool: string;
  action: string;
  target?: string;
  risk: 'low' | 'medium' | 'high';
}

export class PermissionManager {
  private mode: PermissionMode;
  private allowedCommands: Set<string>;
  private blockedPaths: Set<string>;

  constructor(mode: PermissionMode = 'default') {
    this.mode = mode;
    this.allowedCommands = new Set([
      'ls', 'cat', 'head', 'tail', 'grep', 'rg',
      'find', 'wc', 'sort', 'uniq',
    ]);
    this.blockedPaths = new Set([
      '/etc', '/usr', '/bin', '/sbin',
      process.env.HOME + '/.ssh',
      process.env.HOME + '/.gnupg',
    ]);
  }

  async checkPermission(request: PermissionRequest): Promise<boolean> {
    //  bypass 模式：全部允许
    if (this.mode === 'bypassPermissions') {
      return true;
    }

    // 检查路径黑名单
    if (request.target && this.isBlockedPath(request.target)) {
      console.error(`⚠️  访问被阻止：${request.target}`);
      return false;
    }

    // 检查命令白名单
    if (request.action === 'execute') {
      const cmd = request.target?.split(' ')[0];
      if (cmd && !this.allowedCommands.has(cmd)) {
        return this.askUser(request);
      }
    }

    // 根据风险级别决定
    switch (request.risk) {
      case 'low':
        return true;
      case 'medium':
        return this.mode === 'default' ? this.askUser(request) : true;
      case 'high':
        return this.askUser(request);
    }
  }

  private isBlockedPath(path: string): boolean {
    for (const blocked of this.blockedPaths) {
      if (path.startsWith(blocked)) {
        return true;
      }
    }
    return false;
  }

  private async askUser(request: PermissionRequest): Promise<boolean> {
    return new Promise((resolve) => {
      const readline = await import('readline');
      const rl = readline.createInterface({
        input: process.stdin,
        output: process.stdout,
      });

      const riskEmoji = { low: '🟢', medium: '🟡', high: '🔴' };
      
      rl.question(
        `\n${riskEmoji[request.risk]} 权限请求\n` +
        `工具：${request.tool}\n` +
        `操作：${request.action}\n` +
        `目标：${request.target || 'N/A'}\n` +
        `是否允许？(y/n): `,
        (answer) => {
          rl.close();
          resolve(answer.toLowerCase() === 'y');
        }
      );
    });
  }

  assessRisk(tool: string, action: string, target?: string): 'low' | 'medium' | 'high' {
    // 高风险操作
    const highRiskActions = [
      'rm', 'rm_rf', 'chmod', 'chown',
      'sudo', 'curl', 'wget',
      'write_file', 'delete_file',
    ];
    
    if (highRiskActions.includes(action) || 
        highRiskActions.some(a => target?.includes(a))) {
      return 'high';
    }

    // 中等风险
    const mediumRiskActions = [
      'edit_file', 'create_file', 'execute',
    ];
    
    if (mediumRiskActions.includes(action)) {
      return 'medium';
    }

    // 低风险
    return 'low';
  }
}
```

## 4.3 工具沙箱实现

```typescript
// src/security/sandbox.ts

import { spawn } from 'child_process';
import { PermissionManager } from './permissions.js';

interface SandboxConfig {
  timeout?: number;
  maxOutputSize?: number;
  allowedEnv?: string[];
}

export class ToolSandbox {
  private permissions: PermissionManager;
  private config: SandboxConfig;

  constructor(
    permissions: PermissionManager,
    config: SandboxConfig = {}
  ) {
    this.permissions = permissions;
    this.config = {
      timeout: 30000,
      maxOutputSize: 1024 * 1024, // 1MB
      allowedEnv: ['PATH', 'HOME', 'PWD'],
      ...config,
    };
  }

  async executeCommand(
    command: string,
    cwd: string
  ): Promise<{ stdout: string; stderr: string; exitCode: number }> {
    // 权限检查
    const allowed = await this.permissions.checkPermission({
      tool: 'shell',
      action: 'execute',
      target: command,
      risk: this.permissions.assessRisk('shell', 'execute', command),
    });

    if (!allowed) {
      throw new Error('命令执行被权限系统阻止');
    }

    return new Promise((resolve, reject) => {
      const [cmd, ...args] = command.split(' ');
      
      // 过滤环境变量
      const env: Record<string, string> = {};
      for (const key of this.config.allowedEnv || []) {
        if (process.env[key]) {
          env[key] = process.env[key]!;
        }
      }

      const child = spawn(cmd, args, {
        cwd,
        env,
        shell: false, // 禁用 shell 注入
        stdio: ['ignore', 'pipe', 'pipe'],
      });

      let stdout = '';
      let stderr = '';
      let timedOut = false;

      // 超时处理
      const timeoutId = setTimeout(() => {
        timedOut = true;
        child.kill('SIGKILL');
      }, this.config.timeout);

      child.stdout.on('data', (data) => {
        stdout += data.toString();
        if (stdout.length > this.config.maxOutputSize!) {
          child.kill('SIGKILL');
        }
      });

      child.stderr.on('data', (data) => {
        stderr += data.toString();
        if (stderr.length > this.config.maxOutputSize!) {
          child.kill('SIGKILL');
        }
      });

      child.on('close', (code) => {
        clearTimeout(timeoutId);
        if (timedOut) {
          reject(new Error(`命令超时 (${this.config.timeout}ms)`));
        } else {
          resolve({
            stdout,
            stderr,
            exitCode: code ?? 1,
          });
        }
      });

      child.on('error', reject);
    });
  }

  async readFile(path: string): Promise<string> {
    const allowed = await this.permissions.checkPermission({
      tool: 'file',
      action: 'read',
      target: path,
      risk: 'low',
    });

    if (!allowed) {
      throw new Error(`读取权限被拒绝：${path}`);
    }

    const { promises: fs } = await import('fs');
    return fs.readFile(path, 'utf-8');
  }

  async writeFile(path: string, content: string): Promise<void> {
    const allowed = await this.permissions.checkPermission({
      tool: 'file',
      action: 'write',
      target: path,
      risk: 'high',
    });

    if (!allowed) {
      throw new Error(`写入权限被拒绝：${path}`);
    }

    const { promises: fs } = await import('fs');
    await fs.writeFile(path, content, 'utf-8');
  }
}
```

## 4.4 安全最佳实践

```typescript
// src/security/best-practices.ts

/**
 * 安全编码实践清单
 */
export const SecurityChecklist = {
  // 1. 输入验证
  validateInput: (input: string): boolean => {
    // 检查路径遍历攻击
    if (input.includes('..') || input.startsWith('/')) {
      return false;
    }
    // 检查命令注入
    const dangerousChars = [';', '|', '&', '$', '`', '(', ')'];
    if (dangerousChars.some(c => input.includes(c))) {
      return false;
    }
    return true;
  },

  // 2. 输出清理
  sanitizeOutput: (output: string): string => {
    // 移除 ANSI 转义序列
    return output.replace(/\x1b\[[0-9;]*m/g, '');
  },

  // 3. 资源限制
  resourceLimits: {
    maxFileSize: 10 * 1024 * 1024, // 10MB
    maxExecutionTime: 30000, // 30s
    maxOutputSize: 1 * 1024 * 1024, // 1MB
    maxConcurrentTools: 5,
  },

  // 4. 审计日志
  logAction: (action: {
    tool: string;
    user: string;
    timestamp: number;
    result: 'success' | 'blocked' | 'error';
  }): void => {
    console.log(`[AUDIT] ${JSON.stringify(action)}`);
  },
};
```
