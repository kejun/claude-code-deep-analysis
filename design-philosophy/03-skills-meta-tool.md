# Skills 作为 Meta-Tool 设计分析

## 1. Skills 系统架构

### Skills 目录结构
```
~/.claude/
├── skills/
│   ├── SKILL.md              # 单文件技能
│   └── pdf/
│       ├── SKILL.md          # 目录技能
│       └── references/       # 引用资源
│
.claude/ (项目级)
├── skills/
│   └── commit/
│       └── SKILL.md
│
<plugin>/
├── skills/
│   └── review-pr/
│       └── SKILL.md
└── commands/
    └── lint.md
```

### 技能加载流程
```javascript
// 技能目录扫描
async function sF6(A, q) {
  let K = P1(), Y = [];
  let z = await K.readdir(A);
  
  for (let w of z) {
    if (w.isDirectory() || w.isSymbolicLink()) {
      let _ = path.join(A, w.name);
      let $ = path.join(_, "SKILL.md");
      
      try {
        let O = await K.readFile($, {encoding: "utf-8"});
        let {frontmatter: H, content: j} = cj(O, $);
        
        Y.push({
          skill: ew4({
            skillName: w.name,
            displayName: H.name,
            description: H.description || kc(j, "Skill"),
            markdownContent: j,
            allowedTools: pI(H["allowed-tools"]),
            model: H.model === "inherit" ? void 0 : O5(H.model),
            userInvocable: cX1(H["user-invocable"]),
            disableModelInvocation: cX1(H["disable-model-invocation"]),
            hooks: sw4(H, w.name),
            paths: Te9(H),  // 条件路径
            trigger: tw4(H, w.name)
          }),
          filePath: $
        });
      } catch {}
    }
  }
  return Y;
}
```

---

## 2. SKILL.md 文件格式

### 标准格式
```markdown
---
name: 显示名称
description: 技能描述
when_to_use: 何时使用此技能
version: 1.0.0
model: claude-sonnet-4-5-20250929  # 或 inherit
user-invocable: true  # 用户是否可直接调用
disable-model-invocation: false  # 是否禁止模型自动调用
allowed-tools: Read, Edit, Bash  # 允许的工具
argument-hint: <arguments>  # 参数提示
arguments:
  - name: file
    description: 文件路径
  - name: mode
    description: 操作模式
paths:
  - "**/*.ts"  # 条件触发路径
context: fork  # 执行上下文
agent: Plan  # 使用的子代理
---

# 技能内容

这里是技能的详细指令...

## 步骤

1. 第一步...
2. 第二步...

## 示例

\`\`\`bash
/技能名 参数
\`\`\`
```

### Frontmatter 字段详解

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| name | string | 目录名 | 技能显示名称 |
| description | string | 自动提取 | 技能描述 |
| when_to_use | string | - | 使用时机说明 |
| version | string | - | 版本号 |
| model | string | inherit | 使用的模型 |
| user-invocable | boolean | true | 用户可调用 |
| disable-model-invocation | boolean | false | 禁止自动调用 |
| allowed-tools | string[] | 全部 | 允许的工具列表 |
| argument-hint | string | - | 参数提示 |
| arguments | array | - | 参数定义 |
| paths | string[] | - | 条件触发路径 |
| context | string | - | 执行上下文 (fork) |
| agent | string | - | 子代理类型 |

---

## 3. 自动发现和共享机制

### 技能发现流程
```javascript
// 多目录技能发现
async function wN8(A) {
  let q = path.join(_A(), "skills");           // 用户技能
  let K = path.join(oW(), ".claude", "skills"); // 管理技能
  let Y = ON8("skills", A);                     // 项目技能
  
  y(`Loading skills from: managed=${K}, user=${q}, project=[${Y.join(", ")}]`);
  
  let [z, w, _] = await Promise.all([
    sF6(K, "policySettings"),    // 管理技能
    nJ("userSettings") ? sF6(q, "userSettings") : [],  // 用户技能
    nJ("projectSettings") ? 
      Promise.all(Y.map(W => sF6(W, "projectSettings"))) : []  // 项目技能
  ]);
  
  // 去重处理
  let J = new Map, D = [];
  for (let {skill: W, filePath: G} of j) {
    let Z = await fe9(G);  // 获取真实路径
    if (Z === null) { D.push(W); continue; }
    
    let f = J.get(Z);
    if (f !== void 0) {
      y(`Skipping duplicate skill '${W.name}' from ${W.source}`);
      continue;
    }
    J.set(Z, W.source);
    D.push(W);
  }
  
  return D;
}
```

### 条件技能激活
```javascript
// 基于文件路径的条件技能
function kW6(A, q) {
  if (tF6.size === 0) return [];
  let K = [];
  
  for (let [Y, z] of tF6) {
    if (z.type !== "prompt" || !z.paths || z.paths.length === 0)
      continue;
    
    let w = ignore.default().add(z.paths);
    
    for (let _ of A) {
      let $ = path.isAbsolute(_) ? path.relative(q, _) : _;
      if (w.ignores($)) {
        ve.set(Y, z);
        tF6.delete(Y);
        _N8.add(Y);
        K.push(Y);
        y(`[skills] Activated conditional skill '${Y}'`);
        break;
      }
    }
  }
  return K;
}
```

### 插件技能共享
```javascript
// 插件技能市场
async function j24(A, q, K, Y, z, w, _ = new Set) {
  let $ = await sa9(A, A, _);  // 扫描目录
  let O = ta9($);              // 去重
  let H = [];
  
  for (let j of O) {
    let J = aa9(j.filePath, j.baseDir, q);  // 生成技能名
    let D = bF6(J, j, K, Y, z, WX1(j.filePath), w);
    if (D) H.push(D);
  }
  return H;
}

// 技能命名规则
function aa9(A, q, K) {
  if (WX1(A)) {  // skill.md 文件
    let z = path.dirname(A);
    let w = path.dirname(z);
    let _ = path.basename(z);
    let $ = w.startsWith(q) ? w.slice(q.length).replace(/^\//, "") : "";
    let O = $ ? $.split("/").join(":") : "";
    return O ? `${K}:${O}:${_}` : `${K}:${_}`;
  } else {
    let z = path.dirname(A);
    let w = path.basename(A).replace(/\.md$/, "");
    let _ = z.startsWith(q) ? z.slice(q.length).replace(/^\//, "") : "";
    let $ = _ ? _.split("/").join(":") : "";
    return $ ? `${K}:${$}:${w}` : `${K}:${w}`;
  }
}
```

---

## 4. 降低重复 Prompt 消耗

### Prompt 模板系统
```javascript
// 技能 Prompt 生成
async function getPromptForCommand(V, v) {
  let L = M ? `Base directory for this skill: ${M}\n\n${z}` : z;
  
  // 变量替换
  L = OW6(L, V, !0, $);  // 替换参数
  L = L.replace(/\$\{CLAUDE_SESSION_ID\}/g, d1());
  
  // 状态注入
  L = await nB(L, {
    ...v,
    async getAppState() {
      let S = await v.getAppState();
      return {
        ...S,
        toolPermissionContext: {
          ...S.toolPermissionContext,
          alwaysAllowRules: {
            ...S.toolPermissionContext.alwaysAllowRules,
            command: w  // 允许的工具
          }
        }
      };
    }
  }, `/${A}`);
  
  return [{type: "text", text: L}];
}
```

### 技能描述自动提取
```javascript
// 从内容提取描述
function kc(O, A) {
  // 提取第一段作为描述
  let lines = O.split("\n").filter(l => l.trim());
  return lines[0]?.slice(0, 200) || A;
}

// 检查用户是否自定义描述
function gy(A, q) {
  if (A && A !== q) return A;
  return null;  // 使用自动提取
}
```

### 工具权限预定义
```javascript
// 解析 allowed-tools
function pI(A) {
  if (typeof A === "string")
    return hF6(A, z);  // 解析逗号分隔
  if (Array.isArray(A))
    return A.map(I => typeof I === "string" ? hF6(I, z) : I);
  return [];
}

// 工具别名处理
function hF6(A, q) {
  // 处理工具别名和插件工具
  if (A.startsWith("select:"))
    return A;  // 插件工具
  return A;
}
```

---

## 5. 技能执行上下文

### Fork 模式
```javascript
// Fork 上下文配置
context: fork  # 在 SKILL.md 中指定

// Fork 执行
if (H.context === "fork")
  G = "fork";
```

### 子代理集成
```javascript
// 指定子代理
agent: Plan  # 使用规划代理

// 子代理约束
var rJ1 = {
  agentType: "Plan",
  whenToUse: "Software architect agent for designing implementation plans",
  disallowedTools: [Edit, Write],  // 禁止的工具
  getSystemPrompt: () => `
    CRITICAL: This is a READ-ONLY task. 
    You CANNOT edit, write, or modify any files.
  `
};
```

---

## 6. 技能触发器

### 命令触发
```javascript
// 触发器定义
function tw4(A, q) {
  // 从 frontmatter 提取触发器配置
  if (A.trigger) return A.trigger;
  return null;
}

// 触发器类型
{
  "type": "pattern",
  "pattern": "commit.*",
  "action": "run-skill"
}
```

### 文件路径触发
```javascript
// 条件路径解析
function Te9(A) {
  if (!A.paths || typeof A.paths !== "string") return;
  
  let q = l21(A.paths).map(K => {
    return K.endsWith("/**") ? K.slice(0, -3) : K;
  }).filter(K => K.length > 0);
  
  if (q.length === 0 || q.every(K => K === "**")) return;
  return q;
}
```

---

## 7. 技能与 Commands 的区别

| 特性 | Skills | Commands |
|------|--------|----------|
| 文件格式 | SKILL.md | *.md |
| 目录结构 | 支持子目录 | 扁平结构 |
| Frontmatter | 完整支持 | 部分支持 |
| 子代理 | 支持 | 不支持 |
| 条件触发 | 支持 paths | 不支持 |
| 插件来源 | 首选 | 兼容 |

### Commands 兼容层
```javascript
// 旧版 Commands 加载
async function Ee9(A) {
  let q = await Cc("commands", A);
  let K = Ne9(q);  // 去重
  let Y = [];
  
  for (let {baseDir: z, filePath: w, frontmatter: _, content: $} of K) {
    Y.push({
      skill: ew4({
        skillName: ke9({baseDir: z, filePath: w}),
        markdownContent: $,
        loadedFrom: "commands_DEPRECATED"  // 标记为旧版
      }),
      filePath: w
    });
  }
  return Y;
}
```

---

## 8. 技能性能优化

### 缓存机制
```javascript
// 技能缓存清除
function iX1() {
  wN8.cache?.clear?.();
  Cc.cache?.clear?.();
  tF6.clear();
  _N8.clear();
}

// 动态技能发现缓存
let ve = new Map();    // 已激活技能
let tF6 = new Map();   // 条件技能
let _N8 = new Set();   // 已激活的条件技能名
```

### 懒加载
```javascript
// 仅在需要时加载技能
async function vW6(A) {
  if (A.length === 0) return;
  
  let q = new Set(ve.keys());
  let K = await Promise.all(A.map(z => sF6(z, "projectSettings")));
  
  // 增量更新
  for (let z = K.length - 1; z >= 0; z--)
    for (let {skill: w} of K[z] ?? [])
      if (w.type === "prompt")
        ve.set(w.name, w);
  
  let Y = K.flat().length;
  if (Y > 0) {
    let z = [...ve.keys()].filter(w => !q.has(w));
    if (z.length > 0)
      n("tengu_dynamic_skills_changed", {
        source: "file_operation",
        previousCount: q.size,
        newCount: ve.size,
        addedCount: z.length
      });
  }
}
```

---

## 总结

Skills 系统作为 Meta-Tool 的核心价值：

1. **知识封装**：将常见 workflow 封装成可复用技能包
2. **自动发现**：多目录扫描，条件激活，插件共享
3. **效率提升**：减少重复 prompt，预定义工具和权限
4. **灵活扩展**：支持子代理、fork 上下文、触发器
5. **向后兼容**：支持旧版 Commands 格式
