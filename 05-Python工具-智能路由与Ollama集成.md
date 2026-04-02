# Python 工具：智能路由器与 Ollama 集成

## 1. 概述

OpenClaude 项目包含两个独立的 Python 工具，它们运行在 Claude Code 进程之外，作为辅助工具提供额外的模型路由和本地部署支持：

| 文件 | 用途 | 位置 |
|------|------|------|
| `smart_router.py` | 多 Provider 智能路由 | 根目录 |
| `ollama_provider.py` | Ollama 本地模型集成 | 根目录 |

这些 Python 工具是**独立运行的服务器端组件**，与 TypeScript 代码通过环境变量和 HTTP API 进行通信。

---

## 2. Smart Router (smart_router.py)

### 2.1 概述

`smart_router.py` 实现了一个**智能多 Provider 路由器**，能够：
- 启动时 ping 所有配置的 Provider
- 按延迟、成本和健康状态评分
- 为每个请求选择最优 Provider
- 失败时自动切换到备用 Provider
- 通过实时请求时间学习改进路由

### 2.2 核心架构

```python
class Provider:
    name: str
    ping_url: str
    api_key_env: str
    cost_per_1k_tokens: float
    big_model: str
    small_model: str
    latency_ms: float = 9999.0          # 启动基准测试
    healthy: bool = True
    request_count: int = 0
    error_count: int = 0
    avg_latency_ms: float = 9999.0      # 滚动平均（运行时）
```

### 2.3 默认 Provider 列表

```python
def build_default_providers() -> list[Provider]:
    return [
        Provider(
            name='openai',
            ping_url='https://api.openai.com/v1/models',
            api_key_env='OPENAI_API_KEY',
            cost_per_1k_tokens=0.002,
            big_model=os.getenv('BIG_MODEL', 'gpt-4.1'),
            small_model=os.getenv('SMALL_MODEL', 'gpt-4.1-mini'),
        ),
        Provider(
            name='gemini',
            ping_url='https://generativelanguage.googleapis.com/v1/models',
            api_key_env='GEMINI_API_KEY',
            cost_per_1k_tokens=0.0005,
            big_model=os.getenv('BIG_MODEL', 'gemini-2.5-pro'),
            small_model=os.getenv('SMALL_MODEL', 'gemini-2.0-flash'),
        ),
        Provider(
            name='ollama',
            ping_url=f'{ollama_url}/api/tags',
            api_key_env='',           # Ollama 不需要 API key
            cost_per_1k_tokens=0.0,   # 免费
            big_model=...,
            small_model=...,
        ),
    ]
```

### 2.4 评分系统

```python
def score(self, strategy: str = 'balanced') -> float:
    """
    分数越低 = Provider 越好
    """
    if not self.healthy or not self.is_configured:
        return float('inf')

    latency_score = self.avg_latency_ms / 1000.0    # 归一化到秒
    cost_score = self.cost_per_1k_tokens * 100     # 归一化到相似尺度
    error_penalty = self.error_rate * 500          # 错误率重罚

    if strategy == 'latency':
        return latency_score + error_penalty
    elif strategy == 'cost':
        return cost_score + error_penalty
    else:  # balanced
        return (latency_score * 0.5) + (cost_score * 0.5) + error_penalty
```

### 2.5 初始化与健康检查

```python
async def initialize(self) -> None:
    """启动时对所有 Provider 进行基准测试"""
    await asyncio.gather(
        *[self._ping_provider(p) for p in self.providers],
        return_exceptions=True,
    )
    # 记录可用 Provider

async def _ping_provider(self, provider: Provider) -> None:
    """测量 Provider 健康端点的延迟"""
    async with httpx.AsyncClient(timeout=5.0) as client:
        resp = await client.get(provider.ping_url, headers=headers)
        if resp.status_code in (200, 400, 401, 403):
            provider.healthy = True
            provider.latency_ms = elapsed_ms
            provider.avg_latency_ms = elapsed_ms
        else:
            provider.healthy = False
```

### 2.6 主路由逻辑

```python
async def route(
    self,
    messages: list[dict],
    claude_model: str = 'claude-sonnet',
    attempt: int = 0,
    exclude_providers: Optional[list[str]] = None,
) -> dict:
    """为请求选择最优 Provider"""
    # 1. 过滤不可用 Provider
    available = [p for p in self.providers
                 if p.healthy and p.is_configured and p.name not in exclude]

    # 2. 按评分选择最低分 Provider
    provider = min(available, key=lambda p: p.score(self.strategy))

    # 3. 大请求用大模型
    model = self.get_model_for_provider(provider, claude_model)

    return {
        'provider': provider.name,
        'model': model,
        'api_key': provider.api_key or 'none',
        'provider_object': provider,
    }
```

### 2.7 大请求识别

```python
def is_large_request(self, messages: list[dict]) -> bool:
    """基于消息长度估算是否为大型请求"""
    total_chars = sum(
        len(str(m.get('content', ''))) for m in messages
    )
    return total_chars > 2000  # >2000 字符 = 大型请求
```

### 2.8 运行时学习

```python
async def record_result(
    self,
    provider_name: str,
    success: bool,
    duration_ms: float,
) -> None:
    """记录请求结果，更新 Provider 分数"""
    provider.request_count += 1
    if success:
        self._update_latency(provider, duration_ms)  # 指数移动平均
    else:
        provider.error_count += 1
        # 连续失败 >70% 错误率 → 标记为不健康
        if recent_total >= 3 and (recent_errors / recent_total) > 0.7:
            provider.healthy = False
            asyncio.create_task(self._recheck_provider(provider, delay=60))

def _update_latency(self, provider: Provider, duration_ms: float) -> None:
    """指数移动平均更新延迟追踪"""
    alpha = 0.3  # 新观察的权重
    provider.avg_latency_ms = (
        alpha * duration_ms + (1 - alpha) * provider.avg_latency_ms
    )
```

### 2.9 环境变量配置

```bash
ROUTER_MODE=smart          # 或: fixed
ROUTER_STRATEGY=latency    # 或: cost, balanced
ROUTER_FALLBACK=true       # 自动重试失败
```

---

## 3. Ollama Provider (ollama_provider.py)

### 3.1 概述

`ollama_provider.py` 提供**原生 Ollama 集成**，让 Claude Code 能够与任何本地运行的 Ollama 模型通信，无需 API Key。

### 3.2 核心功能

| 函数 | 用途 |
|------|------|
| `check_ollama_running()` | 检查 Ollama 服务是否运行 |
| `list_ollama_models()` | 列出所有已安装的 Ollama 模型 |
| `normalize_ollama_model()` | 规范化模型名称 |
| `anthropic_to_ollama_messages()` | Anthropic → Ollama 消息格式转换 |
| `ollama_chat()` | 非流式聊天请求 |
| `ollama_chat_stream()` | 流式聊天请求（生成 SSE 格式）|

### 3.3 健康检查

```python
async def check_ollama_running() -> bool:
    try:
        async with httpx.AsyncClient(timeout=3.0) as client:
            resp = await client.get(f'{OLLAMA_BASE_URL}/api/tags')
            return resp.status_code == 200
    except Exception:
        return False
```

### 3.4 模型列表

```python
async def list_ollama_models() -> list[str]:
    try:
        async with httpx.AsyncClient(timeout=5.0) as client:
            resp = await client.get(f'{OLLAMA_BASE_URL}/api/tags')
            resp.raise_for_status()
            data = resp.json()
            return [m['name'] for m in data.get('models', [])]
    except Exception as e:
        logger.warning(f'Could not list Ollama models: {e}')
        return []
```

### 3.5 消息格式转换

```python
def anthropic_to_ollama_messages(messages: list[dict]) -> list[dict]:
    """
    Anthropic 消息格式 → Ollama 消息格式
    处理复杂的 content 块结构
    """
    ollama_messages = []
    for msg in messages:
        role = msg.get('role', 'user')
        content = msg.get('content', '')

        if isinstance(content, str):
            ollama_messages.append({'role': role, 'content': content})
        elif isinstance(content, list):
            text_parts = []
            for block in content:
                if block.get('type') == 'text':
                    text_parts.append(block.get('text', ''))
                elif block.get('type') == 'image':
                    text_parts.append('[image]')
            ollama_messages.append({'role': role, 'content': '\n'.join(text_parts)})
    return ollama_messages
```

### 3.6 非流式请求

```python
async def ollama_chat(
    model: str,
    messages: list[dict],
    system: str | None = None,
    max_tokens: int = 4096,
    temperature: float = 1.0,
) -> dict:
    """Ollama /api/chat 非流式请求"""
    payload = {
        'model': normalize_ollama_model(model),
        'messages': anthropic_to_ollama_messages(messages),
        'stream': False,
        'options': {'num_predict': max_tokens, 'temperature': temperature},
    }

    async with httpx.AsyncClient(timeout=120.0) as client:
        resp = await client.post(f'{OLLAMA_BASE_URL}/api/chat', json=payload)
        resp.raise_for_status()
        data = resp.json()

    # 转换为 Anthropic 格式
    return {
        'id': f'msg_ollama_{data.get("created_at", "unknown")}',
        'type': 'message',
        'role': 'assistant',
        'content': [{'type': 'text', 'text': assistant_text}],
        'model': model,
        'stop_reason': 'end_turn',
        'usage': {
            'input_tokens': data.get('prompt_eval_count', 0),
            'output_tokens': data.get('eval_count', 0),
        },
    }
```

### 3.7 流式请求

`ollama_chat_stream()` 生成 **Anthropic SSE 格式**的流事件，使 Ollama 能够与 Claude Code 的流式处理管道无缝集成：

```python
async def ollama_chat_stream(...) -> AsyncIterator[str]:
    """生成 Anthropic SSE 格式的流式响应"""
    payload = { ..., 'stream': True }

    yield "event: message_start\n"
    yield f'data: {json.dumps({"type": "message_start", "message": {...}})}\n\n'

    yield "event: content_block_start\n"
    yield f'data: {json.dumps({"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}})}\n\n'

    async with httpx.AsyncClient(timeout=120.0) as client:
        async with client.stream('POST', f'{OLLAMA_BASE_URL}/api/chat', json=payload) as resp:
            async for line in resp.aiter_lines():
                chunk = json.loads(line)
                delta_text = chunk.get('message', {}).get('content', '')

                if delta_text:
                    yield "event: content_block_delta\n"
                    yield f'data: {json.dumps({"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": delta_text}})}\n\n'

                if chunk.get('done'):
                    yield "event: message_stop\n"
                    yield f'data: {json.dumps({"type": "message_stop"})}\n\n'
                    break
```

---

## 4. Python 工具使用场景

### 4.1 集成方式

Python 工具不是直接集成到 Claude Code 的 TypeScript 代码中，而是作为**独立服务**运行：

```
┌─────────────────────────────────────────────────┐
│  Claude Code CLI (TypeScript)                    │
│                                                 │
│  环境变量: OLLAMA_BASE_URL, OPENAI_API_KEY 等   │
└─────────────────┬───────────────────────────────┘
                  │ (Python 服务器可能作为 sidecar 运行)
                  ▼
┌─────────────────────────────────────────────────┐
│  smart_router.py / ollama_provider.py           │
│  (作为 HTTP 服务器或被调用)                      │
│                                                 │
│  输出: 路由决策 / Ollama 响应                    │
└─────────────────────────────────────────────────┘
```

### 4.2 使用示例

```bash
# Ollama 集成示例
export PREFERRED_PROVIDER=ollama
export OLLAMA_BASE_URL=http://localhost:11434
export BIG_MODEL=codellama:34b
export SMALL_MODEL=llama3:8b

# Python 工具会返回:
# - 最优 Provider 选择
# - Ollama 模型列表
# - 路由状态报告
```

### 4.3 测试文件

- `test_smart_router.py` — SmartRouter 单元测试
- `test_ollama_provider.py` — Ollama Provider 功能测试

---

## 5. 设计亮点

### 5.1 Smart Router 的自适应学习

使用**指数移动平均（EMA）**追踪实时性能：
- `alpha = 0.3` — 给新观察更高的权重
- 自动对连续失败的 Provider 降级
- 60 秒后重新检查被降级的 Provider

### 5.2 Ollama 的零依赖设计

`ollama_provider.py` 只使用 `httpx`（异步 HTTP 客户端）和 `logging`，不引入重型依赖。

### 5.3 Anthropic SSE 格式生成

Ollama 原生返回的是自己的 SSE 格式，`ollama_chat_stream()` 负责将其**转换**为 Claude Code 期望的 Anthropic SSE 格式，实现无缝集成。
