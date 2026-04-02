# OpenAI Shim 深度解析

## 1. Shim 的设计目标

`src/services/api/openaiShim.ts`（819 行）是 OpenClaude 项目的核心创新。它的设计目标是：**让 Claude Code 的每一个 SDK 调用都能透明地路由到任何兼容 OpenAI Chat Completions API 的模型，同时 Claude Code 本身完全不需要修改。**

### 1.1 鸭式类型（duck typing）策略

Shim 创建了一个**类 Anthropic SDK 的对象**，Claude Code 调用 `.beta.messages.create()` 时，实际执行的是向 OpenAI 兼容 API 发起请求：

```typescript
// openaiShim.ts 导出
export function createOpenAIShimClient(options) {
  const beta = new OpenAIShimBeta({ defaultHeaders })
  return {
    beta,                          // Claude Code 主要使用 beta
    messages: beta.messages,        // 也支持 messages 直接访问
  }
}

// client.ts 中使用
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_OPENAI)) {
  const { createOpenAIShimClient } = await import('./openaiShim.js')
  return createOpenAIShimClient({ defaultHeaders, maxRetries, timeout }) as unknown as Anthropic
  // 注意 as unknown as Anthropic — 这是一个完全不同的对象
}
```

### 1.2 Shim 的类结构

```
OpenAIShimStream          — 流式响应的异步迭代器封装
    └── generator: AsyncGenerator<AnthropicStreamEvent>
    └── controller: AbortController  (Claude Code 用此区分流和错误)

OpenAIShimMessages        — 核心消息创建类
    └── create(params, options) — 发起请求
    └── _doOpenAIRequest()    — OpenAI 兼容请求
    └── _doRequest()           — 路由到 OpenAI 或 Codex
    └── _convertNonStreamingResponse() — 非流式响应转换

OpenAIShimBeta            — beta 命名空间封装
    └── messages: OpenAIShimMessages
```

---

## 2. 消息格式转换

### 2.1 Anthropic → OpenAI 消息格式

Claude Code 发送的消息格式（Anthropic 风格）：

```typescript
// 典型消息结构
{
  role: 'user',
  message: {
    role: 'user',
    content: [
      { type: 'text', text: 'Hello' },
      { type: 'image', source: { type: 'base64', media_type: 'image/png', data: '...' } },
      { type: 'tool_result', tool_use_id: '...', content: '...' },
      { type: 'tool_use', id: '...', name: 'Read', input: {...} },
      { type: 'thinking', thinking: '...' }  // Anthropic 特有
    ]
  }
}
```

Shim 的 `convertMessages()` 转换为 OpenAI 格式：

```typescript
// OpenAI 消息格式
{
  role: 'system',  // 系统消息单独提取
  content: 'You are a helpful assistant...'
}
{
  role: 'user',
  content: 'Hello'  // 或 [{ type: 'image_url', image_url: {...} }, ...]
}
{
  role: 'assistant',
  content: 'I will help you...',
  tool_calls: [
    { id: 'call_xxx', type: 'function', function: { name: 'Read', arguments: '{}' } }
  ]
}
{
  role: 'tool',
  tool_call_id: 'call_xxx',
  content: 'File contents...'
}
```

### 2.2 内容块转换 (convertContentBlocks)

```typescript
function convertContentBlocks(content: unknown):
  | string
  | Array<{ type: 'text' | 'image_url'; text?: string; image_url?: { url: string } }>

// 处理逻辑：
// - text → { type: 'text', text }
// - image (base64) → { type: 'image_url', image_url: { url: 'data:media_type;base64,data' } }
// - image (url) → { type: 'image_url', image_url: { url } }
// - tool_use → 跳过（单独处理）
// - tool_result → 跳过（作为 tool 消息处理）
// - thinking → { type: 'text', text: '<thinking>...</thinking>' }  // 转换为文本标记
```

### 2.3 工具转换 (convertTools)

```typescript
function convertTools(tools) → OpenAITool[]

// 关键处理：
// 1. 过滤掉 ToolSearchTool（与 OpenAI 不相关）
// 2. 对 Agent 工具特殊处理：强制 'message' 和 'subagent_type' 为必填字段
// 3. normalizeSchemaForOpenAI() 确保 OpenAI schema 合规：
//    - 所有 properties 中的 key 必须也在 required 数组中
//    - 这是 OpenAI 严格模式的要求
```

---

## 3. 流式响应转换

### 3.1 OpenAI SSE → Anthropic 流事件

`openaiStreamToAnthropic()` 是一个 **async generator**，将 OpenAI 的 SSE 流式输出转换为 Anthropic 格式的流事件：

```typescript
async function* openaiStreamToAnthropic(
  response: Response,
  model: string
): AsyncGenerator<AnthropicStreamEvent>

// 事件序列示例：
1. message_start
   { type: 'message_start', message: { id, type: 'message', role: 'assistant', content: [], ... } }

2. content_block_start (文本开始)
   { type: 'content_block_start', index: 0, content_block: { type: 'text', text: '' } }

3. content_block_delta (文本增量)
   { type: 'content_block_delta', index: 0, delta: { type: 'text_delta', text: 'Hello' } }
   ... (多个 delta 事件)

4. content_block_stop
   { type: 'content_block_stop', index: 0 }

5. [可选] tool_use 相关事件序列:
   content_block_start (tool_use)
     { type: 'content_block_start', index: 1, content_block: { type: 'tool_use', id, name, input: {} } }
   content_block_delta (参数增量)
     { type: 'content_block_delta', index: 1, delta: { type: 'input_json_delta', partial_json: '{"file' } }
     { type: 'content_block_delta', index: 1, delta: { type: 'input_json_delta', partial_json: '_path"' } }
     ...

6. message_delta
   { type: 'message_delta', delta: { stop_reason: 'tool_use', stop_sequence: null }, usage: {...} }

7. message_stop
   { type: 'message_stop' }
```

### 3.2 finish_reason 映射

```typescript
const stopReason = choice.finish_reason === 'tool_calls'
  ? 'tool_use'        // OpenAI: tool_calls → Anthropic: tool_use
  : choice.finish_reason === 'length'
    ? 'max_tokens'    // OpenAI: length → Anthropic: max_tokens
    : 'end_turn'       // OpenAI: stop → Anthropic: end_turn
```

### 3.3 工具调用流的处理

OpenAI 的工具调用流式传输中，工具调用参数可能分散在多个 chunk 中。Shim 使用 `activeToolCalls` Map 来追踪正在进行的工具调用：

```typescript
const activeToolCalls = new Map<
  number,                      // OpenAI 的 tool_calls index
  { id: string; name: string; index: number }  // Anthropic 的 content block index
>()

// 处理逻辑：
// 1. 当收到带 function.name 的 delta → 新工具调用开始
//    - 关闭当前文本块
//    - 创建新的 tool_use content_block
//    - 记录到 activeToolCalls
// 2. 当收到不带 name 的 delta → 工具参数增量
//    - 从 activeToolCalls 查找对应工具
//    - 发送 input_json_delta
// 3. 当 finish_reason 到达 → 关闭所有活动块
```

---

## 4. 非流式响应转换

`_convertNonStreamingResponse()` 处理非流式响应：

```typescript
private _convertNonStreamingResponse(data, model) {
  // OpenAI 非流式响应结构:
  // { id, model, choices: [{ message: { role, content, tool_calls }, finish_reason }], usage }

  // 转换为 Anthropic 格式:
  // { id, type: 'message', role: 'assistant', content: [...], model, stop_reason, usage }
}
```

---

## 5. Gemini Provider 特殊处理

Shim 在 `createOpenAIShimClient()` 开头处理了 Gemini 的特殊情况：

```typescript
if (process.env.CLAUDE_CODE_USE_GEMINI === '1') {
  // 将 Gemini 环境变量映射到 OpenAI 兼容格式
  process.env.OPENAI_BASE_URL ??=
    process.env.GEMINI_BASE_URL ?? 'https://generativelanguage.googleapis.com/v1beta/openai'
  process.env.OPENAI_API_KEY ??= process.env.GEMINI_API_KEY ?? process.env.GOOGLE_API_KEY ?? ''
  if (process.env.GEMINI_MODEL && !process.env.OPENAI_MODEL) {
    process.env.OPENAI_MODEL = process.env.GEMINI_MODEL
  }
}
```

这允许 Gemini provider 使用相同的 `resolveProviderRequest()` 基础设施。

---

## 6. Codex Shim 协同

当 `request.transport === 'codex_responses'` 时，`openaiShim.ts` 调用 `codexShim.ts` 的函数而非 OpenAI 转换器：

```typescript
if (params.stream) {
  return new OpenAIShimStream(
    request.transport === 'codex_responses'
      ? codexStreamToAnthropic(response, request.resolvedModel)  // Codex 流
      : openaiStreamToAnthropic(response, request.resolvedModel)  // OpenAI 流
  )
}
```

---

## 7. 错误处理

### 7.1 HTTP 错误

```typescript
if (!response.ok) {
  const errorBody = await response.text().catch(() => 'unknown error')
  throw new Error(`OpenAI API error ${response.status}: ${errorBody}`)
}
```

### 7.2 JSON 解析错误

```typescript
try {
  chunk = JSON.parse(trimmed.slice(6))
} catch {
  continue  // 跳过无法解析的行
}
```

### 7.3 请求超时和中止

通过 `options.signal`（AbortSignal）传递中止信号：
```typescript
const response = await fetch(`${request.baseUrl}/chat/completions`, {
  method: 'POST',
  headers,
  body: JSON.stringify(body),
  signal: options?.signal,  // 传入 AbortController signal
})
```

---

## 8. 关键实现细节

### 8.1 Schema 归一化 (normalizeSchemaForOpenAI)

OpenAI 严格模式要求 `properties` 中的每个键也在 `required` 数组中。Anthropic 的 schema 经常省略可选字段的 `required` 声明，导致 400 错误。

```typescript
function normalizeSchemaForOpenAI(schema) {
  if (schema.type !== 'object' || !schema.properties) return schema
  const properties = schema.properties
  const existingRequired = schema.required ?? []
  const allKeys = Object.keys(properties)
  const required = Array.from(new Set([...existingRequired, ...allKeys]))
  return { ...schema, required }
}
```

### 8.2 双工缓冲 (Bidirectional Streaming)

Claude Code 的 REPL 需要同时发送用户输入并接收流式响应。Shim 通过返回 `OpenAIShimStream` 实现双工：

```typescript
class OpenAIShimStream {
  controller = new AbortController()  // 用于中止

  async *[Symbol.asyncIterator]() {
    yield* this.generator
  }
}
```

### 8.3 Token 用量归一化

```typescript
function convertChunkUsage(usage) {
  return {
    input_tokens: usage.prompt_tokens ?? 0,
    output_tokens: usage.completion_tokens ?? 0,
    cache_creation_input_tokens: 0,  // OpenAI 不支持
    cache_read_input_tokens: 0       // OpenAI 不支持
  }
}
```

---

## 9. 限制与已知问题

| 限制 | 说明 |
|------|------|
| 无 prompt 缓存 | Anthropic 的 `cache_control` 头在 OpenAI 请求中被忽略 |
| 无思考模式 | Anthropic 的 `thinking` 块被转换为 `<thinking>` 文本标签 |
| 工具参数延迟累积 | 流式传输中工具参数分散在多个 chunk，需要完整 JSON 才能解析 |
| 32K 默认输出限制 | `max_tokens` 默认 32K，部分模型可能限制更低 |
| 无多模态工具结果 | `tool_result` 内容的 image 块在 tool 消息中被转换为文本 |

---

## 10. 性能特征

- **零额外依赖**: 只使用 Node.js 内置 API
- **流式处理**: 逐行解析 SSE，无需缓冲完整响应
- **惰性初始化**: Shim 在首次需要时才加载
- **内存效率**: async generator 模式，边接收边 yield，无需完整响应缓冲
