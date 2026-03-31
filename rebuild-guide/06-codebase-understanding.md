# 第六章：代码库理解

## 6.1 代码地图生成

Claude Code 的核心能力之一是理解整个代码库。以下是简化版的代码地图实现：

```typescript
// src/tools/codebase-map.ts

import { promises as fs } from 'fs';
import { join, relative } from 'path';

interface CodeSymbol {
  name: string;
  type: 'function' | 'class' | 'interface' | 'const' | 'import';
  file: string;
  line: number;
  signature?: string;
}

interface CodebaseMap {
  root: string;
  files: string[];
  symbols: CodeSymbol[];
  dependencies: Map<string, string[]>;
  generatedAt: number;
}

export class CodebaseMapper {
  private root: string;
  private ignorePatterns: string[];

  constructor(root: string) {
    this.root = root;
    this.ignorePatterns = [
      'node_modules',
      '.git',
      'dist',
      'build',
      '*.min.js',
      '*.bundle.js',
    ];
  }

  async generateMap(): Promise<CodebaseMap> {
    const files = await this.scanFiles();
    const symbols: CodeSymbol[] = [];
    const dependencies = new Map<string, string[]>();

    for (const file of files) {
      const ext = file.split('.').pop();
      
      if (ext === 'ts' || ext === 'tsx') {
        const fileSymbols = await this.extractTypeScriptSymbols(file);
        symbols.push(...fileSymbols);
        
        const deps = await this.extractImports(file);
        dependencies.set(file, deps);
      } else if (ext === 'js' || ext === 'jsx') {
        const fileSymbols = await this.extractJavaScriptSymbols(file);
        symbols.push(...fileSymbols);
      }
    }

    return {
      root: this.root,
      files,
      symbols,
      dependencies,
      generatedAt: Date.now(),
    };
  }

  private async scanFiles(): Promise<string[]> {
    const files: string[] = [];
    
    const scan = async (dir: string): Promise<void> => {
      const entries = await fs.readdir(dir, { withFileTypes: true });
      
      for (const entry of entries) {
        const fullPath = join(dir, entry.name);
        const relPath = relative(this.root, fullPath);
        
        // 检查是否应该忽略
        if (this.ignorePatterns.some(p => {
          if (p.includes('*')) {
            return new RegExp(p.replace('*', '.*')).test(entry.name);
          }
          return entry.name === p || relPath.includes(p);
        })) {
          continue;
        }

        if (entry.isDirectory()) {
          await scan(fullPath);
        } else if (entry.isFile()) {
          files.push(fullPath);
        }
      }
    };

    await scan(this.root);
    return files;
  }

  private async extractTypeScriptSymbols(file: string): Promise<CodeSymbol[]> {
    const content = await fs.readFile(file, 'utf-8');
    const symbols: CodeSymbol[] = [];
    const lines = content.split('\n');

    for (let i = 0; i < lines.length; i++) {
      const line = lines[i];
      
      // 提取函数
      const funcMatch = line.match(
        /^(?:export\s+)?(?:async\s+)?function\s+(\w+)\s*\(/
      );
      if (funcMatch) {
        symbols.push({
          name: funcMatch[1],
          type: 'function',
          file,
          line: i + 1,
          signature: line.trim(),
        });
      }

      // 提取类
      const classMatch = line.match(
        /^(?:export\s+)?class\s+(\w+)(?:\s+extends\s+\w+)?/
      );
      if (classMatch) {
        symbols.push({
          name: classMatch[1],
          type: 'class',
          file,
          line: i + 1,
          signature: line.trim(),
        });
      }

      // 提取接口
      const interfaceMatch = line.match(
        /^(?:export\s+)?interface\s+(\w+)/
      );
      if (interfaceMatch) {
        symbols.push({
          name: interfaceMatch[1],
          type: 'interface',
          file,
          line: i + 1,
        });
      }

      // 提取常量
      const constMatch = line.match(
        /^(?:export\s+)?const\s+(\w+)\s*=/
      );
      if (constMatch) {
        symbols.push({
          name: constMatch[1],
          type: 'const',
          file,
          line: i + 1,
        });
      }
    }

    return symbols;
  }

  private async extractImports(file: string): Promise<string[]> {
    const content = await fs.readFile(file, 'utf-8');
    const imports: string[] = [];

    const importRegex = /(?:import|from)\s+['"]([^'"]+)['"]/g;
    let match;
    
    while ((match = importRegex.exec(content)) !== null) {
      imports.push(match[1]);
    }

    return imports;
  }

  async searchSymbol(name: string): Promise<CodeSymbol[]> {
    const map = await this.generateMap();
    return map.symbols.filter(s => 
      s.name.toLowerCase().includes(name.toLowerCase())
    );
  }

  async getFileContext(file: string, windowSize = 100): Promise<string> {
    const content = await fs.readFile(file, 'utf-8');
    const lines = content.split('\n');
    
    // 返回前 windowSize 行作为上下文
    return lines.slice(0, windowSize).join('\n');
  }
}
```

## 6.2 智能上下文窗口

```typescript
// src/agent/context-window.ts

interface ContextConfig {
  maxTokens: number;
  priorityFiles: string[];
  includeGitStatus: boolean;
}

export class ContextWindowManager {
  private config: ContextConfig;
  private usedTokens = 0;

  constructor(config: ContextConfig) {
    this.config = config;
  }

  async buildContext(input: {
    query: string;
    cwd: string;
    relevantFiles?: string[];
  }): Promise<string> {
    const parts: string[] = [];
    let tokens = 0;

    // 1. 添加 Git 状态
    if (this.config.includeGitStatus) {
      const gitStatus = await this.getGitStatus(input.cwd);
      const gitSection = `## Git 状态\n${gitStatus}`;
      parts.push(gitSection);
      tokens += this.estimateTokens(gitSection);
    }

    // 2. 添加相关文件
    for (const file of input.relevantFiles || []) {
      if (tokens > this.config.maxTokens * 0.8) break;
      
      const content = await this.getFileContext(file);
      const section = `## 文件：${file}\n\`\`\`\n${content}\n\`\`\``;
      parts.push(section);
      tokens += this.estimateTokens(section);
    }

    // 3. 添加用户查询
    const querySection = `## 用户查询\n${input.query}`;
    parts.unshift(querySection);

    return parts.join('\n\n');
  }

  private async getGitStatus(cwd: string): Promise<string> {
    const { exec } = await import('child_process');
    return new Promise((resolve) => {
      exec('git status --short', { cwd }, (err, stdout) => {
        resolve(err ? '无 Git 仓库' : stdout || '无变更');
      });
    });
  }

  private async getFileContext(file: string): Promise<string> {
    const { promises: fs } = await import('fs');
    try {
      const content = await fs.readFile(file, 'utf-8');
      const lines = content.split('\n');
      // 只取前 200 行
      return lines.slice(0, 200).join('\n');
    } catch {
      return '文件无法读取';
    }
  }

  private estimateTokens(text: string): number {
    // 粗略估计：4 字符 ≈ 1 token
    return Math.ceil(text.length / 4);
  }
}
```

## 6.3 相关文件发现

```typescript
// src/tools/relevance.ts

import { CodebaseMapper } from './codebase-map.js';

export class RelevanceFinder {
  private mapper: CodebaseMapper;

  constructor(mapper: CodebaseMapper) {
    this.mapper = mapper;
  }

  async findRelevantFiles(query: string, limit = 10): Promise<string[]> {
    const map = await this.mapper.generateMap();
    const scores: Map<string, number> = new Map();

    // 1. 文件名匹配
    for (const file of map.files) {
      const fileName = file.split('/').pop() || '';
      if (fileName.toLowerCase().includes(query.toLowerCase())) {
        scores.set(file, (scores.get(file) || 0) + 10);
      }
    }

    // 2. 符号名匹配
    for (const symbol of map.symbols) {
      if (symbol.name.toLowerCase().includes(query.toLowerCase())) {
        scores.set(symbol.file, (scores.get(symbol.file) || 0) + 5);
      }
    }

    // 3. 依赖关系传播
    for (const [file, deps] of map.dependencies) {
      if (scores.has(file)) {
        for (const dep of deps) {
          scores.set(dep, (scores.get(dep) || 0) + 2);
        }
      }
    }

    // 排序并返回
    return Array.from(scores.entries())
      .sort((a, b) => b[1] - a[1])
      .slice(0, limit)
      .map(([file]) => file);
  }
}
```
