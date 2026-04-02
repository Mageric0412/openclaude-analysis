# OpenClaude 项目深度分析文档

本文档对 [OpenClaude](https://github.com/Gitlawb/openclaude) 项目进行了全面的深度解析，涵盖项目架构、核心原理、代码实现等各个方面。

---

## 文档索引

### 第一章：[项目概述](./01-项目概述.md)
- 项目背景与核心功能
- 技术栈详解
- 快速开始指南
- 支持的模型列表

### 第二章：[核心架构分析](./02-核心架构分析.md)
- 整体数据流架构
- Provider 系统决策树
- 工具系统架构
- 构建系统与特性标志

### 第三章：[OpenAI Shim 深度解析](./03-OpenAI-Shim深度解析.md)
- 鸭式类型设计策略
- 消息格式转换（Anthropic ↔ OpenAI）
- 流式响应 SSE 转换
- Schema 归一化
- 非流式响应处理

### 第四章：[Codex Shim 与 Provider 系统](./04-Codex-Shim与Provider系统.md)
- Responses API vs Chat Completions API
- Codex 认证系统（OAuth + JWT）
- 工具 Schema 严格化
- 流式事件映射

### 第五章：[Python 工具：智能路由与 Ollama 集成](./05-Python工具-智能路由与Ollama集成.md)
- Smart Router 自适应路由算法
- Ollama Provider 集成
- Anthropic SSE 格式生成

### 第六章：[工具系统详解](./06-工具系统详解.md)
- 工具接口定义
- 工具注册表
- 核心工具（Agent、Bash、文件系统）
- 权限系统
- UI 渲染

### 第七章：[Profile 系统与运行时诊断](./07-Profile系统与运行时诊断.md)
- Provider Profile 管理
- 模型推荐算法
- 运行时诊断（doctor）
- 快速标志（Fast Flags）

### 第八章：[构建系统与 CLI 入口](./08-构建系统与CLI入口.md)
- Bun 构建流程
- 死代码消除
- CLI 快速路径架构
- 启动剖析

### 第九章：[源码变更分析与总结](./09-源码变更分析与总结.md)
- 与原版 Claude Code 的差异
- 核心设计亮点
- 支持的 Provider 矩阵

---

## 快速参考

### 启用 OpenAI Provider
```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY=sk-...
export OPENAI_MODEL=gpt-4o
openclaude
```

### 使用 Ollama
```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=http://localhost:11434/v1
export OPENAI_MODEL=llama3.3:70b
openclaude
```

### 使用 Codex
```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_MODEL=codexplan
openclaude
```

### 开发命令
```bash
bun run build          # 构建
bun run dev            # 构建并运行
bun run dev:ollama     # Ollama profile
bun run doctor:runtime # 运行时诊断
```

---

## 关键文件位置

| 文件 | 说明 |
|------|------|
| `src/services/api/openaiShim.ts` | OpenAI 兼容层（819 行）|
| `src/services/api/codexShim.ts` | Codex Responses API 层（887 行）|
| `src/services/api/providerConfig.ts` | Provider 配置解析（313 行）|
| `src/services/api/client.ts` | API 客户端工厂 |
| `src/tools.ts` | 工具注册表 |
| `src/entrypoints/cli.tsx` | CLI 引导层 |
| `scripts/provider-launch.ts` | Profile 启动器 |
| `scripts/system-check.ts` | 运行时诊断 |
| `smart_router.py` | Python 智能路由器 |
| `ollama_provider.py` | Python Ollama 集成 |
