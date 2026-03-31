# 代码引用索引

## 关键函数和数据结构位置

### Edit 强制先读后写

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `gF6` | cli.js | 行 hash 验证函数 |
| `Gs9` | cli.js | SHA256 hash 计算 |
| `Og` | cli.js | 解析 LINE#HASH 引用 |
| `h44` | cli.js | 编辑操作处理 |

### Hooks 系统

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `ea9` | cli.js | 从插件配置提取 hooks |
| `_g` | cli.js | 加载插件 hooks |
| `uA6` | cli.js | 注册 hooks 到全局 |
| `e56` | cli.js | Hooks 模块入口 |

### Skills 系统

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `sF6` | cli.js | 扫描技能目录 |
| `J24` | cli.js | 加载插件技能 |
| `bF6` | cli.js | 从 markdown 创建命令 |
| `ew4` | cli.js | 创建技能对象 |
| `wN8` | cli.js | 加载所有技能 |
| `kW6` | cli.js | 条件技能激活 |

### MCP 系统

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `gR` | cli.js | 连接 MCP 服务器 |
| `nk` | cli.js | 获取 MCP 工具列表 |
| `W96` | cli.js | 获取 MCP 命令列表 |
| `P96` | cli.js | 获取 MCP 资源列表 |
| `mO4` | cli.js | 调用 MCP 工具 |
| `EAY` | cli.js | 处理 Elicitation |

### Agent 系统

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `tJ1` | cli.js | 获取内置 Agent 列表 |
| `QB` | cli.js | Plan Agent 定义 |
| `S44` | cli.js | Status Line Agent |
| `x44` | cli.js | Guide Agent |

### 文件读取限制

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `HN8` | cli.js | 获取最大 Token 限制 |
| `ge9` | cli.js | 禁止读取的文件扩展名 |
| `he9` | cli.js | 禁止读取的设备文件 |
| `z_4` | cli.js | 文件读取主函数 |
| `Y_4` | cli.js | Token 限制检查 |

### Shell 钩子

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `bT8` | cli.js | 查找 shell 配置文件 |
| `us9` | cli.js | 创建 shell 快照 |
| `oe9` | cli.js | 环境变量白名单过滤 |
| `Qt9` | cli.js | 快照超时设置 |

### 权限验证

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `checkPermissions` | cli.js | 工具权限检查 |
| `IM` | cli.js | 权限策略匹配 |
| `pA` | cli.js | 获取策略设置 |
| `b56` | cli.js | 获取已知市场列表 |
| `PQ9` | cli.js | 获取黑名单 |

### Elicitation 系统

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `zp6` | cli.js | 处理 Elicitation 请求 |
| `wp6` | cli.js | 处理 Elicitation 响应 |
| `L6Y` | cli.js | 查找 Elicitation 队列 |
| `E6Y` | cli.js | 判断 Elicitation 模式 |
| `hc` | cli.js | 检查 Elicitation 是否启用 |

### 插件系统

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `jz` | cli.js | 获取启用的插件 |
| `TX` | cli.js | 加载已安装插件 |
| `sG8` | cli.js | 保存插件安装信息 |
| `Aq4` | cli.js | 卸载插件 |
| `qD1` | cli.js | 获取插件 git commit |

### 会话管理

| 函数/变量 | 位置 | 说明 |
|-----------|------|------|
| `d1` | cli.js | 生成会话 ID |
| `Ee` | cli.js | 获取设置文件路径 |
| `it` | cli.js | 读取设置文件 |
| `pA` | cli.js | 获取活动设置 |

---

## 常量定义

### Hook 生命周期节点
```javascript
let hookTypes = [
  "PreToolUse", "PostToolUse", "PostToolUseFailure",
  "Notification", "UserPromptSubmit", "SessionStart",
  "SessionEnd", "Stop", "SubagentStart", "SubagentStop",
  "PreCompact", "PermissionRequest", "Setup",
  "TeammateIdle", "TaskCompleted", "Elicitation",
  "ElicitationResult", "ConfigChange",
  "WorktreeCreate", "WorktreeRemove"
];
```

### 禁止读取的文件类型
```javascript
let ge9 = new Set([
  "png", "jpg", "jpeg", "gif", "webp",
  "mp3", "wav", "flac", "ogg", "aac", "m4a",
  "zip", "rar", "tar", "gz", "bz2", "7z",
  "exe", "dll", "so", "dylib", "class", "jar"
]);
```

### 禁止读取的设备文件
```javascript
let he9 = new Set([
  "/dev/zero", "/dev/random", "/dev/urandom",
  "/dev/full", "/dev/stdin", "/dev/tty",
  "/dev/console", "/dev/stdout", "/dev/stderr"
]);
```

### 环境变量白名单 (Unix)
```javascript
let unixEnvWhitelist = [
  "HOME", "LOGNAME", "PATH", "SHELL", "TERM", "USER"
];
```

### 环境变量白名单 (Windows)
```javascript
let winEnvWhitelist = [
  "APPDATA", "HOMEDRIVE", "HOMEPATH", "LOCALAPPDATA",
  "PATH", "PROCESSOR_ARCHITECTURE", "SYSTEMDRIVE",
  "SYSTEMROOT", "TEMP", "USERNAME", "USERPROFILE"
];
```

---

## 配置 Schema

### Skill Frontmatter Schema
```yaml
name: string              # 显示名称
description: string       # 描述
when_to_use: string       # 使用时机
version: string           # 版本号
model: string             # 模型 (或 inherit)
user-invocable: boolean   # 用户可调用
disable-model-invocation: boolean  # 禁止自动调用
allowed-tools: string[]   # 允许的工具
argument-hint: string     # 参数提示
arguments:                # 参数定义
  - name: string
    description: string
paths: string[]           # 条件路径
context: fork             # 执行上下文
agent: string             # 子代理
```

### Hooks Config Schema
```yaml
hooks:
  PreToolUse:
    - matcher:
        tool: string
        command: string
      hooks: string[]
  PostToolUse:
    - matcher: {...}
      hooks: string[]
  UserPromptSubmit:
    - matcher: {...}
      hooks: string[]
```

### Plugin Manifest Schema
```yaml
name: string
version: string
description: string
skillsPath: string
commandsPath: string
hooks: {...}
mcpServers: {...}
```

---

## 错误码定义

| 错误码 | 说明 |
|--------|------|
| 1 | 文件在拒绝的目录中 |
| 4 | 二进制文件无法读取 |
| 7 | 无效的 pages 参数 |
| 8 | pages 范围超出限制 |
| 9 | 设备文件会阻塞 |
| 126 | Shell 执行错误 |

---

## 性能参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `Q24` | 1800000 | Shell 快照超时 (30 分钟) |
| `eG8` | 50000 | 插件超时 |
| `qq4` | 400000 | 插件大小限制 |
| `SI` | 50 | 插件数量限制 |
| `OAY` | 100000000 | MCP 工具超时 |
| `WAY` | 900000 | MCP 认证缓存 (15 分钟) |
| `xO4` | 60000 | MCP 请求超时 (60 秒) |
| `LV8` | 3 | 本地 MCP 批处理大小 |
| `fAY` | 20 | 远程 MCP 批处理大小 |
| `CH4` | 3 | Diff 上下文行数 |
| `Pe9` | 102400 | 文件内容 hash 阈值 |
| `TM1` | 25000 | MCP 输出最大 Token |

---

## 环境变量

| 变量 | 说明 |
|------|------|
| `CLAUDE_CODE_SHELL` | 覆盖默认 shell |
| `CLAUDE_CODE_SESSION_ID` | 会话 ID |
| `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` | 文件读取 Token 限制 |
| `CLAUDE_CODE_PLUGIN_CACHE_DIR` | 插件缓存目录 |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | 插件种子目录 |
| `CLAUDE_CODE_TMPDIR` | 临时目录 |
| `ENABLE_CLAUDEAI_MCP_SERVERS` | 启用 claude.ai MCP |
| `MCP_TIMEOUT` | MCP 超时 |
| `MCP_TOOL_TIMEOUT` | MCP 工具超时 |
| `MAX_MCP_OUTPUT_TOKENS` | MCP 输出 Token 限制 |
| `FORCE_CODE_TERMINAL` | 强制代码终端模式 |
| `CLAUDE_CODE_IDE_HOST_OVERRIDE` | IDE 主机覆盖 |
| `CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL` | 跳过 IDE 扩展安装 |
