# 构建系统与 CLI 入口

## 1. 构建系统概述

OpenClaude 使用 **Bun** 作为构建工具，`scripts/build.ts` 负责将 TypeScript 源码打包为单个可执行文件 `dist/cli.mjs`。

### 1.1 构建流程图

```
src/entrypoints/cli.tsx (入口)
        │
        ▼
scripts/build.ts
        │
        ├── 扫描所有 .ts/.tsx 文件
        ├── 解析 feature() 调用
        ├── 死代码消除 (DCE)
        ├── 生成特征标志 stub
        ├── 解析 import/export 依赖
        ├── 打包为单个 ESM 文件
        │
        ▼
dist/cli.mjs (输出)
        │
        ├── Node.js 可执行（bin/openclaude）
        └── bun 运行时可执行（bun run dev）
```

---

## 2. 构建脚本详解 (scripts/build.ts)

### 2.1 核心构建步骤

```typescript
// 伪代码
async function build() {
  // 1. 解析所有 TypeScript 源文件
  const sourceFiles = await glob('src/**/*.ts', 'src/**/*.tsx')

  // 2. 分析 feature() 调用
  const featureFlags = analyzeFeatureFlags(sourceFiles)

  // 3. 替换 feature() 为常量
  //    feature('PROACTIVE') → false (外部构建)
  //    feature('USER_TYPE') → 'ant' 或 'external'

  // 4. 打包
  await bundle({
    entry: 'src/entrypoints/cli.tsx',
    output: 'dist/cli.mjs',
    format: 'esm',
    target: 'node20',
    // ... 其他选项
  })
}
```

### 2.2 特性标志替换表

| 特性标志 | 外部构建值 | 说明 |
|---------|-----------|------|
| `feature('PROACTIVE')` | `false` | 主动建议功能 |
| `feature('KAIROS')` | `false` | KAIROS 平台功能 |
| `feature('AGENT_TRIGGERS')` | `false` | Agent 触发器 |
| `feature('COORDINATOR_MODE')` | `false` | 协调器模式 |
| `feature('WEB_BROWSER_TOOL')` | `false` | Web 浏览器工具 |
| `feature('TERMINAL_PANEL')` | `false` | 终端面板 |
| `feature('WORKFLOW_SCRIPTS')` | `false` | 工作流脚本 |
| `feature('USER_TYPE')` | `'external'` | 用户类型 |
| `process.env.USER_TYPE === 'ant'` | `false` | Anthropic 构建 |

---

## 3. CLI 入口层 (src/entrypoints/cli.tsx)

### 3.1 职责

`cli.tsx` 是 Claude Code 的引导层，负责：
1. **快速路径分离** — 对特殊标志（`--version`）零模块加载
2. **环境验证** — 在加载完整 CLI 前验证 Provider 环境
3. **子命令分发** — 路由到正确的处理模块
4. **启动剖析** — 记录每个启动阶段的时间点

### 3.2 快速路径架构

```typescript
async function main() {
  const args = process.argv.slice(2)

  // === 快速路径 ===
  if (args.length === 1 && (args[0] === '--version' || ...)) {
    console.log(`${MACRO.DISPLAY_VERSION}`)
    return  // 零模块加载！
  }

  // === 环境验证 ===
  validateProviderEnvOrExit()

  // === 特殊子命令 ===
  if (args[0] === 'remote-control' || args[0] === 'bridge') {
    await bridgeMain(args.slice(1))
    return
  }

  if (args[0] === 'daemon') {
    await daemonMain(args.slice(1))
    return
  }

  // === 默认：加载完整 CLI ===
  const { main: cliMain } = await import('../main.js')
  await cliMain()
}
```

### 3.3 启动剖析 (Startup Profiler)

```typescript
const { profileCheckpoint } = await import('../utils/startupProfiler.js')

profileCheckpoint('cli_entry')
// ... 各种分支
profileCheckpoint('cli_before_main_import')
const { main: cliMain } = await import('../main.js')
profileCheckpoint('cli_after_main_import')
await cliMain()
profileCheckpoint('cli_after_main_complete')
```

---

## 4. 主 CLI (src/main.tsx)

`main.tsx` 是完整的 CLI 实现，包含：
- Ink React 渲染器初始化
- 终端 UI 组件
- 会话管理
- 消息循环
- 用户交互处理

这是一个 **802KB** 的大型文件，是 Claude Code 功能的核心实现。

---

## 5. 条件编译与死代码消除

### 5.1 feature() 函数

```typescript
// bun:bundle 内置函数
function feature(name: string): boolean {
  // 在构建时由 bundler 替换为常量
  // 外部构建: 所有特性默认为 false
  // ANT 构建: 根据 GrowthBook 配置启用
}
```

### 5.2 条件导入

```typescript
// 只有启用了对应特性才导入
if (feature('COORDINATOR_MODE')) {
  const coordinatorModule = require('./coordinator/coordinatorMode.js')
  // ...
}
```

### 5.3 环境变量条件

```typescript
// 这些在模块评估时求值
const REPLTool = process.env.USER_TYPE === 'ant'
  ? require('./tools/REPLTool/REPLTool.js').REPLTool
  : null
```

---

## 6. bin/openclaude 入口脚本

```bash
#!/usr/bin/env node
// bin/openclaude
// 简单的 Node.js shim，实际执行 dist/cli.mjs

const { spawn } = require('child_process')
const path = require('path')

const cliPath = path.join(__dirname, '..', 'dist', 'cli.mjs')
spawn('node', [cliPath, ...process.argv.slice(2)], {
  stdio: 'inherit',
  cwd: process.cwd(),
  env: process.env,
})
```

---

## 7. npm 包配置 (package.json)

```json
{
  "name": "@gitlawb/openclaude",
  "version": "0.1.5",
  "type": "module",
  "bin": {
    "openclaude": "./bin/openclaude"
  },
  "files": [
    "bin/",
    "dist/cli.mjs",
    "README.md"
  ],
  "scripts": {
    "build": "bun run scripts/build.ts",
    "dev": "bun run build && node dist/cli.mjs",
    "dev:profile": "bun run scripts/provider-launch.ts",
    "dev:openai": "bun run scripts/provider-launch.ts openai",
    "dev:ollama": "bun run scripts/provider-launch.ts ollama",
    "dev:codex": "bun run scripts/provider-launch.ts codex",
    "smoke": "bun run build && node dist/cli.mjs --version",
    "doctor:runtime": "bun run scripts/system-check.ts",
    "hardening:check": "bun run smoke && bun run doctor:runtime",
    "hardening:strict": "bun run typecheck && bun run hardening:check",
    "prepack": "npm run build"
  }
}
```

---

## 8. 构建产物

### 8.1 产物文件

```
dist/
└── cli.mjs    # 单个 ESM 文件，包含所有代码
```

### 8.2 源码映射

构建时生成 source map，保存在文件末尾的 base64 编码中：
```
//# sourceMappingURL=data:application/json;charset=utf-8;base64,...
```

---

## 9. 构建验证

### 9.1 烟雾测试

```bash
bun run smoke
# = bun run build && node dist/cli.mjs --version
# 验证构建成功且 CLI 可执行
```

### 9.2 硬化检查

```bash
bun run hardening:check
# = smoke + doctor:runtime

bun run hardening:strict
# = typecheck + hardening:check
```

---

## 10. TypeScript 配置

### tsconfig.json 关键配置

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "lib": ["ES2022"],
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "jsx": "react-jsx",
    "jsxImportSource": "react"
  },
  "include": ["src/**/*", "scripts/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

---

## 11. 环境变量与构建时决策

| 变量 | 构建时? | 运行时? | 说明 |
|------|--------|--------|------|
| `CLAUDE_CODE_USE_OPENAI` | — | ✅ | 启用 OpenAI provider |
| `CLAUDE_CODE_SIMPLE` | — | ✅ | 简单模式 |
| `USER_TYPE` | ✅ | ✅ | ant 或 external |
| `CLAUDE_CODE_DISABLE_THINKING` | — | ✅ | 禁用思考模式 |
| `CLAUDE_CODE_REMOTE` | — | ✅ | 远程会话环境 |
| `NODE_ENV` | — | ✅ | test/development/production |
