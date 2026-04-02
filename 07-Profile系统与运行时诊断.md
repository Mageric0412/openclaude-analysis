# Profile 系统与运行时诊断

## 1. Profile 系统概述

OpenClaude 的 Profile 系统（`src/utils/providerProfile.ts` 和相关脚本）提供了一种**持久化的、基于配置文件的运行时环境管理**方式。用户可以预先配置好不同 Provider 的环境变量，通过简单的 `bun run dev:ollama` 或 `bun run dev:codex` 命令启动，而无需记住复杂的环境变量组合。

---

## 2. Profile 类型定义

```typescript
type ProviderProfile = 'openai' | 'ollama' | 'codex' | 'gemini'

type ProfileFile = {
  profile: ProviderProfile
  env: Record<string, string>   // 要设置的环境变量
  ollamaBaseUrl?: string        // Ollama 专用
  ollamaModel?: string          // Ollama 专用
}
```

---

## 3. Profile 文件格式

Profile 保存在 `.openclaude-profile.json`（工作目录中）：

```json
{
  "profile": "ollama",
  "env": {
    "CLAUDE_CODE_USE_OPENAI": "1",
    "OPENAI_BASE_URL": "http://localhost:11434/v1",
    "OPENAI_MODEL": "llama3.1:8b"
  },
  "ollamaBaseUrl": "http://localhost:11434",
  "ollamaModel": "llama3.1:8b"
}
```

---

## 4. Provider 启动器 (scripts/provider-launch.ts)

### 4.1 启动流程

```typescript
async function main() {
  const options = parseLaunchOptions(process.argv.slice(2))

  // 1. 加载持久化 Profile（如果存在）
  const persisted = loadPersistedProfile()

  // 2. 解析请求的 Profile
  let profile: ProviderProfile
  if (requestedProfile === 'auto') {
    if (persisted) {
      profile = persisted.profile  // 优先使用持久化
    } else if (await hasLocalOllama()) {
      profile = selectAutoProfile()  // 自动选择
    } else {
      profile = 'openai'            // 默认 OpenAI
    }
  } else {
    profile = requestedProfile
  }

  // 3. 构建环境变量
  const env = await buildLaunchEnv({ profile, persisted, goal })

  // 4. 快速标志应用
  if (options.fast) {
    applyFastFlags(env)  // 设置 CLAUDE_CODE_SIMPLE 等
  }

  // 5. Provider 特定验证
  if (profile === 'gemini' && !env.GEMINI_API_KEY) { ... }
  if (profile === 'openai' && (!env.OPENAI_API_KEY || ...)) { ... }
  if (profile === 'codex') { /* 验证 Codex 认证 */ }

  // 6. 运行时诊断
  const doctorCode = await runProcess('bun', ['run', 'scripts/system-check.ts'], env)
  if (doctorCode !== 0) process.exit(doctorCode)

  // 7. 构建
  const buildCode = await runProcess('bun', ['run', 'build'], env)
  if (buildCode !== 0) process.exit(buildCode)

  // 8. 运行 CLI
  await runProcess('node', ['dist/cli.mjs', ...options.passthroughArgs], env)
}
```

### 4.2 启动选项

```typescript
type LaunchOptions = {
  requestedProfile: ProviderProfile | 'auto' | null
  passthroughArgs: string[]      // 传递给 CLI 的参数
  fast: boolean                 // 应用快速标志
  goal: 'latency' | 'balanced' | 'coding'  // 优化目标
}
```

支持的命令：
```bash
bun run dev:profile     # 使用持久化 profile 或自动选择
bun run dev:openai      # OpenAI profile
bun run dev:ollama      # Ollama profile
bun run dev:codex       # Codex profile
bun run dev:gemini      # Gemini profile
bun run dev:ollama --fast --goal coding  # Ollama + 快速模式 + coding 优化
```

---

## 5. Profile 初始化 (scripts/provider-bootstrap.ts)

```typescript
// 使用示例
bun run profile:init -- --provider ollama --model llama3.1:8b
bun run profile:init -- --provider openai --api-key sk-...
bun run profile:init -- --provider codex --model codexplan
bun run profile:init -- --provider ollama --goal coding  # 根据目标自动选择模型
```

---

## 6. 模型推荐 (scripts/provider-recommend.ts)

### 6.1 推荐系统

```typescript
// 评估目标
type Goal = 'latency' | 'balanced' | 'coding'

// 推荐算法考虑因素：
// - 模型大小（延迟敏感度）
// - 上下文窗口大小
// - 编码能力（coding 目标）
// - 内存需求
```

### 6.2 推荐命令

```bash
# 推荐最佳模型（不应用）
bun run profile:recommend -- --goal coding --benchmark

# 推荐并应用
bun run profile:auto -- --goal latency
```

---

## 7. Ollama 发现 (scripts/provider-discovery.ts)

```typescript
// 检查 Ollama 是否可用
async function hasLocalOllama(): Promise<boolean>

// 获取 Ollama 聊天基础 URL
function getOllamaChatBaseUrl(): string

// 列出可用模型
async function listOllamaModels(): Promise<string[]>
```

---

## 8. 运行时诊断 (scripts/system-check.ts)

### 8.1 检查项目

| 检查项 | 内容 |
|--------|------|
| Node.js 版本 | 要求 >= 20 |
| Bun 运行时 | 检测 Bun 版本 |
| 构建产物 | 检查 `dist/cli.mjs` 是否存在 |
| Provider 模式 | 确认使用哪个 provider |
| 环境变量 | OPENAI_API_KEY、OPENAI_MODEL、OPENAI_BASE_URL 等 |
| Provider 可达性 | 实际 ping API 端点（4秒超时）|
| Ollama 处理器模式 | 检测 Ollama 模型是否在 CPU 上运行 |

### 8.2 检查结果类型

```typescript
type CheckResult = {
  ok: boolean
  label: string
  detail?: string
}
```

### 8.3 诊断命令

```bash
bun run doctor:runtime        # 人类可读输出
bun run doctor:runtime:json   # JSON 格式输出
bun run doctor:report        # 保存到 reports/doctor-runtime.json
```

### 8.4 典型诊断输出

```
[PASS] Node.js version - 22.0.0
[PASS] Bun runtime - 1.3.11
[PASS] Build artifacts - dist/cli.mjs
[PASS] Provider mode - OpenAI-compatible provider enabled.
[PASS] OPENAI_MODEL - gpt-4o
[PASS] OPENAI_BASE_URL - https://api.openai.com/v1
[PASS] OPENAI_API_KEY - Configured.
[PASS] Provider reachability - Reached https://api.openai.com/v1/models (status 200).
[PASS] Ollama processor mode - Skipped (provider URL is not local).

Runtime checks completed successfully.
```

---

## 9. 快速标志 (Fast Flags)

```typescript
function applyFastFlags(env: NodeJS.ProcessEnv): NodeJS.ProcessEnv {
  env.CLAUDE_CODE_SIMPLE = '1'              // 简单模式：只用 Bash/Read/Edit
  env.CLAUDE_CODE_DISABLE_THINKING = '1'    // 禁用思考模式
  env.DISABLE_INTERLEAVED_THINKING = '1'    // 禁用交织思考
  env.DISABLE_AUTO_COMPACT = '1'            // 禁用自动压缩
  env.CLAUDE_CODE_DISABLE_AUTO_MEMORY = '1' // 禁用自动记忆
  env.CLAUDE_CODE_DISABLE_BACKGROUND_TASKS = '1' // 禁用后台任务
  return env
}
```

---

## 10. Profile 自动选择逻辑

```typescript
function selectAutoProfile(resolvedModel: string | null): ProviderProfile {
  // 如果指定了模型且 Ollama 可用，使用 Ollama
  if (resolvedModel) return 'ollama'

  // 否则默认 OpenAI
  return 'openai'
}
```

---

## 11. Profile 环境变量构建

`buildLaunchEnv()` 根据 Profile 类型构建正确的环境变量：

```typescript
async function buildLaunchEnv(options: {
  profile: ProviderProfile
  persisted: ProfileFile | null
  goal: Goal
  getOllamaChatBaseUrl: () => string
  resolveOllamaDefaultModel: () => string
}): Promise<NodeJS.ProcessEnv> {
  // 根据 profile 类型设置环境变量
  switch (options.profile) {
    case 'openai':
      return {
        CLAUDE_CODE_USE_OPENAI: '1',
        OPENAI_API_KEY: '...',
        OPENAI_MODEL: 'gpt-4o',
        OPENAI_BASE_URL: 'https://api.openai.com/v1',
      }
    case 'ollama':
      return {
        CLAUDE_CODE_USE_OPENAI: '1',
        OPENAI_BASE_URL: options.getOllamaChatBaseUrl(),
        OPENAI_MODEL: options.resolveOllamaDefaultModel(),
        // 无需 OPENAI_API_KEY（本地）
      }
    case 'codex':
      return {
        CLAUDE_CODE_USE_OPENAI: '1',
        OPENAI_MODEL: 'codexplan',
        // Codex 认证通过 CODEX_API_KEY 或 auth.json
      }
    case 'gemini':
      return {
        CLAUDE_CODE_USE_GEMINI: '1',
        GEMINI_API_KEY: '...',
        GEMINI_MODEL: '...',
      }
  }
}
```

---

## 12. 完整开发工作流

```
# 首次设置
bun run profile:init -- --provider ollama --model llama3.1:8b

# 日常使用
bun run dev:ollama              # 使用持久化的 Ollama profile
bun run dev:profile             # 使用持久化的任意 profile
bun run dev:ollama --fast      # Ollama + 快速模式

# 模型推荐
bun run profile:recommend -- --goal coding --benchmark
bun run profile:auto -- --goal latency   # 推荐并应用

# 诊断
bun run doctor:runtime         # 检查运行时环境
bun run hardening:check        # 烟雾测试 + 运行时诊断
bun run hardening:strict        # 类型检查 + 硬化检查
```
