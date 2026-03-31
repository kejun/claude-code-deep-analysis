# Claude Code 开源重建实战指南

> 51 万行 TS 源码如何"抄作业" —— 小团队用 Bun + 权限控制 + 工具沙箱快速搭建 CLI Agent

## 📚 目录

| 章节 | 主题 | 内容概要 |
|------|------|----------|
| [01](./01-overview.md) | 概述 | 核心洞察、重建路线图、技术栈选择 |
| [02](./02-project-setup.md) | 项目搭建 | Bun 项目初始化、目录结构、入口文件 |
| [03](./03-agent-loop.md) | Agent Loop | 核心循环实现、Prompt 分层注入、记忆系统 |
| [04](./04-permissions.md) | 权限控制 | 三种权限模式、工具沙箱、安全实践 |
| [05](./05-tools.md) | 工具系统 | 工具注册表、文件/Shell/搜索工具 |
| [06](./06-codebase-understanding.md) | 代码库理解 | 代码地图、上下文窗口、相关文件发现 |
| [07](./07-ui-implementation.md) | UI 实现 | Ink 终端 UI、进度指示器、确认对话框 |
| [08](./08-plugins.md) | 插件系统 | 插件架构、管理器、示例插件 |
| [09](./09-rebuild-case-study.md) | 实战案例 | 参考仓库分析、重建策略、里程碑规划 |
| [10](./10-summary.md) | 总结 | 核心要点、FAQ、下一步行动 |

## 🚀 快速开始

```bash
# 进入指南目录
cd /tmp/claude-code-analysis/rebuild-guide

# 阅读概述
cat 01-overview.md

# 开始实践
cat 02-project-setup.md
```

## 💡 核心理念

### 极简 Harness 哲学

```
CLI Agent = Agent Loop + 工具集 + 权限控制

不需要复杂的 RAG 或向量库，
核心仅需 1 个健壮的 Agent Loop + 一组可靠工具，
即可覆盖 90% 的生产场景。
```

### 分层 Prompt 注入

- **System Prompt**: 基础角色定义
- **Workflow Prompt**: 动态加载当前环境
- **Reminder**: 每轮对话更新时间和状态

### 安全优先

- 三种权限模式（default/bypass/dangerous）
- 工具沙箱隔离
- 命令白名单 + 路径黑名单
- 审计日志

## 📦 技术栈

| 组件 | 方案 | 理由 |
|------|------|------|
| 运行时 | Bun | 启动快，兼容 Node.js |
| 语言 | TypeScript | 类型安全，生态丰富 |
| UI | Ink (React) | 声明式，易维护 |
| LLM | Claude API | 代码理解能力强 |
| 搜索 | ripgrep | 极速代码搜索 |

## 🎯 重建路线

```
Phase 1: 基础框架 (1-2 周)
├── Bun + TypeScript 项目搭建
├── 基础 Agent Loop 实现
└── 简单工具集

Phase 2: 权限与安全 (1 周)
├── 三种权限模式实现
├── 工具沙箱机制
└── 命令确认流程

Phase 3: 代码库理解 (1-2 周)
├── 代码地图生成
├── 上下文窗口管理
└── 记忆系统

Phase 4: 生产增强 (持续)
├── 插件系统
├── IDE 集成
└── 性能优化
```

## 📖 推荐阅读顺序

1. **新手**: 01 → 02 → 03 → 05 → 07
2. **安全优先**: 01 → 04 → 05 → 03
3. **快速 MVP**: 01 → 02 → 03 → 05 → 10
4. **完整实现**: 按顺序阅读全部章节

## 🔗 参考资源

- [Open Interpreter](https://github.com/KillianLucas/open-interpreter)
- [Aider](https://github.com/Aider-AI/aider)
- [Ink](https://github.com/vadimdemedes/ink)
- [Claude API](https://docs.anthropic.com/)
- [Bun](https://bun.sh/)

## 📝 许可证

本指南采用 MIT 许可证，可自由使用、修改和分发。

---

**最后更新**: 2026-04-01  
**版本**: 1.0.0  
**作者**: AI Assistant
