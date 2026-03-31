# 第二章：项目搭建

## 2.1 初始化 Bun 项目

```bash
# 创建项目目录
mkdir -p claude-code-clone && cd claude-code-clone

# 初始化 Bun 项目
bun init -y

# 安装核心依赖
bun add @anthropic-ai/sdk ink ink-select-input ink-text-input react
bun add -d @types/react @types/node typescript

# 配置 tsconfig.json
cat > tsconfig.json << 'TSCONFIG'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022"],
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
TSCONFIG
```

## 2.2 项目结构

```
claude-code-clone/
├── src/
│   ├── index.ts              # 入口文件
│   ├── agent/
│   │   ├── loop.ts           # Agent 核心循环
│   │   ├── prompt.ts         # Prompt 管理
│   │   └── memory.ts         # 记忆系统
│   ├── tools/
│   │   ├── index.ts          # 工具注册表
│   │   ├── file.ts           # 文件操作工具
│   │   ├── shell.ts          # 命令执行工具
│   │   └── search.ts         # 代码搜索工具
│   ├── security/
│   │   ├── permissions.ts    # 权限控制
│   │   └── sandbox.ts        # 沙箱机制
│   ├── ui/
│   │   ├── terminal.tsx      # 终端 UI 组件
│   │   └── spinner.tsx       # 加载动画
│   └── utils/
│       ├── config.ts         # 配置管理
│       └── logger.ts         # 日志系统
├── .claude/                   # 配置目录
│   ├── settings.json         # 用户设置
│   └── memory.md             # 持久化记忆
├── package.json
├── tsconfig.json
└── bunfig.toml
```

## 2.3 入口文件 (src/index.ts)

```typescript
#!/usr/bin/env bun

import { render } from 'ink';
import { App } from './ui/terminal.js';
import { AgentLoop } from './agent/loop.js';
import { loadConfig } from './utils/config.js';
import { registerTools } from './tools/index.js';
import { PermissionManager } from './security/permissions.js';

async function main() {
  // 加载配置
  const config = await loadConfig();
  
  // 初始化权限管理器
  const permissions = new PermissionManager(config.permissionMode);
  
  // 注册工具
  const tools = registerTools(permissions);
  
  // 创建 Agent 循环
  const agent = new AgentLoop({
    apiKey: config.apiKey,
    model: config.model || 'claude-sonnet-4-20250514',
    tools,
    onMessage: (msg) => console.log(msg),
  });
  
  // 渲染终端 UI
  const { unmount } = render(<App agent={agent} />);
  
  // 优雅退出
  process.on('SIGINT', () => {
    unmount();
    process.exit(0);
  });
}

main().catch(console.error);
```

## 2.4 package.json 配置

```json
{
  "name": "claude-code-clone",
  "version": "0.1.0",
  "type": "module",
  "bin": {
    "claude-clone": "./dist/index.js"
  },
  "scripts": {
    "dev": "bun run src/index.ts",
    "build": "bun build src/index.ts --outdir dist --target bun",
    "start": "bun run dist/index.js",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.32.0",
    "ink": "^5.0.1",
    "ink-select-input": "^6.2.0",
    "ink-text-input": "^6.0.0",
    "react": "^18.3.1"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "typescript": "^5.5.4"
  }
}
```
