# Codex Shim 与 Provider 配置系统

## 1. Codex Shim 概述

`src/services/api/codexShim.ts`（887 行）是 OpenClaude 项目中专门针对 **ChatGPT Codex 后端**（`chatgpt.com/backend-api/codex`）的适配层。与 OpenAI shim 不同，Codex 使用的是 OpenAI 的 **Responses API**（而非 Chat Completions API），这带来了不同的消息格式、流式事件和认证机制。

### 1.1 Responses API vs Chat Completions API

| 特性 | Chat Completions | Responses API |
|------|-----------------|---------------|
| Endpoint | `/v1/chat/completions` | `/v1/responses` |
| 消息格式 | `{ messages: [...] }` | `{ input: [...] }` |
| 工具格式 | `functions` | `tools` (structured) |
| 流式事件 | `data: [DONE]` | `event: / data:` 格式 |
| 工具调用 | `finish_reason: 'tool_calls'` | 独立事件类型 |

---

## 2. Codex 认证系统

### 2.1 凭证解析 (resolveCodexApiCredentials)

Codex 使用 OAuth 令牌而非简单的 API Key：

```typescript
export function resolveCodexApiCredentials(
  env: NodeJS.ProcessEnv = process.env
): ResolvedCodexCredentials
  apiKey: string           // access_token
  accountId?: string       // chatgpt_account_id (必需)
  authPath?: string        // auth.json 文件路径
  source: 'env' | 'auth.json' | 'none'

// 优先级:
// 1. CODEX_API_KEY 环境变量
// 2. ~/.codex/auth.json (或 CODEX_HOME/auth.json, 或 CODEX_AUTH_JSON_PATH)
```

### 2.2 auth.json 结构支持

`loadCodexAuthJson()` 支持多种嵌套路径格式：

```typescript
// 支持的 access_token 路径
'access_token'
'accessToken'
'tokens.access_token'
'tokens.accessToken'
'auth.access_token'
'auth.accessToken'
'token.access_token'
'token.accessToken'
'tokens.id_token'
'tokens.idToken'

// 支持的 account_id 路径
'account_id'
'accountId'
'tokens.account_id'
'tokens.accountId'
'auth.account_id'
'auth.accountId'
```

### 2.3 JWT 解析

`decodeJwtPayload()` 从 access_token 中解析 JWT payload，提取 `https://api.openai.com/auth.chatgpt_account_id` 声明：

```typescript
function decodeJwtPayload(token: string): Record<string, unknown> | undefined {
  // JWT 格式: header.payload.signature
  // Base64 解码 payload 部分
  const normalized = parts[1].replace(/-/g, '+').replace(/_/g, '/')
  const padded = normalized + '='.repeat((4 - normalized.length % 4) % 4)
  return JSON.parse(Buffer.from(padded, 'base64').toString('utf8'))
}
```

---

## 3. 消息格式转换 (Codex)

### 3.1 Anthropic → Responses Input

`convertAnthropicMessagesToResponsesInput()` 将 Anthropic 格式转换为 Codex Responses API 格式：

```typescript
// Anthropic 消息
{ role: 'user', message: { role: 'user', content: [...] } }
{ role: 'assistant', message: { role: 'assistant', content: [...] } }
{ role: 'user', message: { content: [{ type: 'tool_result', tool_use_id: '...', content: '...' }] } }

// Codex Responses Input 格式 (ResponsesInputItem[])
{ type: 'message', role: 'user', content: [{ type: 'input_text', text: '...' }] }
{ type: 'message', role: 'assistant', content: [{ type: 'output_text', text: '...' }] }
{ type: 'function_call', id: 'fc_xxx', call_id: 'call_xxx', name: 'Read', arguments: '{}' }
{ type: 'function_call_output', call_id: 'call_xxx', output: '...' }
```

### 3.2 内容块转换

`convertContentBlocksToResponsesParts()` 处理：

| Anthropic 块类型 | Responses 部分类型 |
|-----------------|-------------------|
| `text` | `input_text` 或 `output_text` |
| `image` (base64) | `input_image` (data URI) |
| `image` (url) | `input_image` (URL) |
| `tool_use` | 跳过（作为 function_call 处理）|
| `tool_result` | 跳过（作为 function_call_output 处理）|
| `thinking` | `input_text` / `output_text` 带有 `<thinking>` 标签 |

---

## 4. 工具转换 (Codex)

### 4.1 Schema 严格化 (enforceStrictSchema)

Codex Responses API 要求更严格的 schema：

```typescript
function enforceStrictSchema(schema): Record<string, unknown> {
  // 1. 删除不允许的关键词
  delete record['$schema']
  delete record['propertyNames']

  // 2. 所有 object 类型强制 additionalProperties: false
  if (record.type === 'object') {
    record.additionalProperties = false

    // 3. 所有 properties 必须在 required 中
    if (properties) {
      record.required = Object.keys(enforcedProps)
    }
  }

  // 4. 递归处理嵌套
  if ('items' in record) { ... }
  if ('anyOf' in record) { ... }
  if ('oneOf' in record) { ... }
  if ('allOf' in record) { ... }
}
```

### 4.2 严格 Schema 验证 (isStrictResponsesSchema)

在发送前验证 schema 是否满足 Codex 严格要求：

```typescript
function isStrictResponsesSchema(schema): boolean {
  // 检查:
  // - object 类型有 properties 时，required 包含所有 keys
  // - 嵌套的 anyOf/oneOf/allOf/items 都满足要求
  // - 空 required 数组是可以的
}
```

### 4.3 工具转换为 Responses 格式

```typescript
function convertToolsToResponsesTools(tools): ResponsesTool[] {
  return tools
    .filter(tool => tool.name && tool.name !== 'ToolSearchTool')
    .map(tool => ({
      type: 'function',
      name: tool.name ?? 'tool',
      description: tool.description ?? '',
      parameters: enforceStrictSchema(rawParameters),
      strict: true  // Codex 强制使用严格模式
    }))
}
```

---

## 5. 请求构建 (performCodexRequest)

```typescript
export async function performCodexRequest(options): Promise<Response> {
  const body = {
    model: options.request.resolvedModel,        // e.g., 'gpt-5.4'
    input: convertAnthropicMessagesToResponsesInput(params.messages),
    store: false,
    stream: true,
    ...(instructions && { instructions }),         // 系统提示
    ...(toolChoice && { tool_choice: toolChoice }),
    ...(tools && { tools: convertedTools, parallel_tool_calls: true, tool_choice: 'auto' }),
    ...(reasoning && { reasoning })                // 推理努力 (high/medium/low)
  }

  const headers = {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${credentials.apiKey}`,
    'chatgpt-account-id': credentials.accountId,  // 必需
    originator: 'openclaude'                      // 标识来源
  }

  return fetch(`${options.request.baseUrl}/responses`, {
    method: 'POST',
    headers,
    body: JSON.stringify(body),
    signal
  })
}
```

---

## 6. 流式事件处理 (codexStreamToAnthropic)

### 6.1 Codex SSE 事件格式

```
event: response.output_item.added
data: {"item": {"type": "function_call", "id": "fc_xxx", "call_id": "call_xxx", "name": "Read", "arguments": "{}"}}

event: response.content_part.added
data: {"part": {"type": "output_text"}}

event: response.output_text.delta
data: {"delta": "Hello"}

event: response.output_item.done
data: {"item": {"type": "function_call", ...}}

event: response.completed
data: {"response": {"id": "...", "output": [...], "usage": {...}}}
```

### 6.2 事件处理逻辑

```typescript
async function* codexStreamToAnthropic(response, model): AsyncGenerator<AnthropicStreamEvent>

// 事件映射:
// response.output_item.added (function_call)
→ content_block_start { type: 'tool_use', id, name, input: {} }
→ content_block_delta (初始参数)

// response.content_part.added (output_text)
→ 如果还没开始文本块，发送 content_block_start

// response.output_text.delta
→ content_block_delta { type: 'text_delta', text: delta }

// response.function_call_arguments.delta
→ content_block_delta { type: 'input_json_delta', partial_json: delta }

// response.output_item.done (function_call)
→ content_block_stop

// response.completed / response.incomplete
→ message_delta { stop_reason, usage }
→ message_stop
```

### 6.3 工具调用追踪

```typescript
const toolBlocksByItemId = new Map<
  string,                    // Codex item id
  { index: number; toolUseId: string }
>()

// 追踪活动文本块
let activeTextBlockIndex: number | null = null
let nextContentBlockIndex = 0
```

---

## 7. 非流式响应处理

```typescript
export function convertCodexResponseToAnthropicMessage(
  data: Record<string, any>,
  model: string
): Record<string, unknown> {
  // Codex 非流式响应:
  // { id, model, output: [
  //   { type: 'message', content: [{ type: 'output_text', text: '...' }] },
  //   { type: 'function_call', id: 'fc_xxx', call_id: 'call_xxx', name: 'Read', arguments: '{}' }
  // ], usage: {...} }
}
```

---

## 8. Provider 配置解析 (providerConfig.ts)

### 8.1 模型描述符解析 (parseModelDescriptor)

```typescript
function parseModelDescriptor(model: string): ModelDescriptor
  raw: string           // 原始输入
  baseModel: string     // 解析后的基础模型名
  reasoning?: { effort: 'low' | 'medium' | 'high' }  // 推理配置

// 支持格式:
// - "codexplan" → baseModel: 'gpt-5.4', reasoning: { effort: 'high' }
// - "codexspark" → baseModel: 'gpt-5.3-codex-spark'
// - "gpt-4o?reasoning=high" → baseModel: 'gpt-4o', reasoning: { effort: 'high' }
```

### 8.2 URL 本地检测

```typescript
export function isLocalProviderUrl(baseUrl: string | undefined): boolean {
  try {
    return new Set(['localhost', '127.0.0.1', '::1']).has(new URL(baseUrl).hostname)
  } catch {
    return false
  }
}
```

### 8.3 Codex Base URL 检测

```typescript
export function isCodexBaseUrl(baseUrl: string | undefined): boolean {
  try {
    const parsed = new URL(baseUrl)
    return (
      parsed.hostname === 'chatgpt.com' &&
      parsed.pathname.replace(/\/+$/, '') === '/backend-api/codex'
    )
  } catch {
    return false
  }
}
```

### 8.4 请求解析结果 (ResolvedProviderRequest)

```typescript
export type ResolvedProviderRequest = {
  transport: 'chat_completions' | 'codex_responses'
  requestedModel: string    // 用户指定的模型名
  resolvedModel: string      // 解析后（alias 展开）的模型名
  baseUrl: string           // API 基础 URL
  reasoning?: {
    effort: 'low' | 'medium' | 'high'
  }
}
```

---

## 9. 推理能力（Reasoning Effort）

Codex 模型支持 `reasoning` 参数来控制推理努力程度：

```typescript
// 模型别名定义
const CODEX_ALIAS_MODELS = {
  codexplan: {
    model: 'gpt-5.4',
    reasoningEffort: 'high',
  },
  codexspark: {
    model: 'gpt-5.3-codex-spark',
    // 无 reasoningEffort，使用默认值
  }
}

// 使用示例
// "codexplan" → model=gpt-5.4, reasoning={ effort: 'high' }
// "codexspark" → model=gpt-5.3-codex-spark
// "gpt-4o?reasoning=medium" → model=gpt-4o, reasoning={ effort: 'medium' }
```

---

## 10. 完整 Provider 请求流程图

```
resolveProviderRequest({ model: 'codexplan' })
        │
        ▼
  parseModelDescriptor('codexplan')
        │
        ├── baseModel: 'gpt-5.4'
        ├── reasoning: { effort: 'high' }
        └── 识别为 Codex alias
        │
        ▼
  isCodexAlias('codexplan') → true
        │
        ▼
  transport = 'codex_responses'
  baseUrl = 'https://chatgpt.com/backend-api/codex'
        │
        ▼
  OpenAIShimMessages._doRequest()
        │
        ├── resolveCodexApiCredentials()
        │     ├── 检查 CODEX_API_KEY
        │     ├── 读取 ~/.codex/auth.json
        │     └── 提取 access_token + chatgpt_account_id
        │
        ▼
  performCodexRequest({ ...credentials, params, request })
        │
        ▼
  POST https://chatgpt.com/backend-api/codex/responses
        │
        ▼
  codexStreamToAnthropic(response) → AnthropicStreamEvent[]
```

---

## 11. 与 OpenAI Shim 的对比

| 方面 | OpenAI Shim | Codex Shim |
|------|-------------|------------|
| 目标 API | Chat Completions | Responses API |
| Endpoint | `/chat/completions` | `/responses` |
| 工具格式 | `functions` | `tools` (strict) |
| 消息格式 | `messages[]` | `input[]` | 认证 | Bearer Token | Bearer Token + Account ID |
| 流式事件 | OpenAI SSE | 自定义 event/data 格式 |
| Schema 要求 | `required` 超集 | `additionalProperties: false` + strict |
| 推理参数 | 不支持 | `reasoning: { effort }` |
