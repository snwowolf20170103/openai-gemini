# 项目功能梳理

本项目提供一个与 OpenAI API 兼容的 HTTP 接口，但实际由 Google Gemini API 提供能力。它可以无服务器方式部署到多种平台（Node、Deno、Bun、Cloudflare Workers、Netlify Functions/Edge、Vercel Edge），以低成本/免费额度满足个人/开发用途。

- 代码入口：src/worker.mjs（一个标准 Fetch 处理器，适配所有运行时）
- 主要路由：/v1/chat/completions、/v1/embeddings、/v1/models
- 鉴权方式：读取请求头 Authorization: Bearer <你的 Gemini API Key>，并透传为 x-goog-api-key
- CORS：统一设置 Access-Control-Allow-Origin: *，支持 OPTIONS 预检

## 功能概览

1) 与 OpenAI 兼容的路由与数据结构
- chat/completions
  - 支持 messages、工具调用（tools/tool_calls）、response_format、stream 流式返回等
  - 将 OpenAI 风格的请求字段转换为 Gemini 的 generationConfig、system_instruction、contents、tools 等
  - 将 Gemini 的响应转换为 OpenAI 形状（chat.completion 或 chat.completion.chunk），并映射 finish_reason、usage
- embeddings
  - 批量向量化 /v1/embeddings，返回 OpenAI 形状的嵌入结果
- models
  - 列出可用模型，返回 OpenAI 形状的模型清单

2) 模型与默认值
- 支持直接指定 Gemini 名称或以 models/ 前缀的完整 ID
- 支持前缀：gemini-、gemma-、learnlm-
- chat 默认模型：gemini-2.0-flash
- embeddings 默认模型：text-embedding-004
- 内置搜索工具注入（Web Search）：
  - 模型名以 :search 结尾时自动添加 googleSearch 工具
  - 或当传入模型名以 -search-preview 结尾时也会注入

3) 参数映射与兼容性
- OpenAI -> Gemini generationConfig：
  - frequency_penalty -> frequencyPenalty
  - presence_penalty -> presencePenalty
  - max_tokens / max_completion_tokens -> maxOutputTokens
  - temperature -> temperature
  - top_p -> topP
  - top_k(非标准) -> topK
  - n(<=8) -> candidateCount（注意：流式模式不支持多候选）
  - stop(string|array, 最多 5 个) -> stopSequences
  - seed -> seed
- response_format：
  - json_object -> responseMimeType: application/json
  - json_schema -> responseSchema（会进行适配：删除 strict、删除 additionalProperties=false），如 schema 顶层包含 enum 则使用 responseMimeType: text/x.enum
  - text -> responseMimeType: text/plain
- parallel_tool_calls：Gemini 中始终并行，参数不生效

4) 消息与工具调用
- 支持角色：system、user、assistant、tool
  - system -> system_instruction
  - assistant -> model
  - tool -> functionResponse（需要上一条 assistant 的 functionCall 作为关联）
- 支持 content 多模态输入（按 OpenAI 规范）：
  - 纯文本
  - 图像：image_url（支持 http(s) 远程拉取或 data URL，都会转为 inlineData 上传）
  - 音频：input_audio（base64 数据，按 format 设置 mimeType）
  - 如果一条 user 消息仅包含图片，会追加一个空文本，满足 Gemini 对文本的要求
- 工具调用（functions）
  - tools: [{ type: "function", function: { name, parameters } }]
  - tool_calls: [{ type: "function", id, function: { name, arguments(JSON 字符串) } }]
  - tool_choice: string | { type: "function", function: { name } }，会映射为 Gemini 的 function_calling_config

5) 流式输出（SSE）
- 非流式：/models/<name>:generateContent，聚合为一次性 OpenAI 响应
- 流式：/models/<name>:streamGenerateContent?alt=sse
  - 将 Gemini 的 SSE 数据解析并转换为 OpenAI chat.completion.chunk 事件
  - 首帧包含 role: assistant，后续增量通过 delta 累积
  - 支持 stream_options.include_usage：若开启，会在最后的事件中附带 usage

6) Usage/Finish reason 映射
- usage：从 Gemini usageMetadata 转换为 prompt_tokens、completion_tokens、total_tokens
- finish_reason：
  - STOP -> stop
  - MAX_TOKENS -> length
  - SAFETY / RECITATION -> content_filter
  - 存在工具调用时 -> tool_calls
- 若触发安全拦截（promptFeedback.blockReason），会返回空 choice 并标记 content_filter
- 项目默认发送 safetySettings（所有类目阈值 BLOCK_NONE）

7) Embeddings
- 接口：/v1/embeddings
- 入参：model, input（string 或 string[]），可选 dimensions（outputDimensionality）
- 实现：调用 batchEmbedContents，将每条 input 映射为一个请求
- 返回：OpenAI 形状的列表对象，包含索引与向量

8) Models
- 接口：/v1/models（GET）
- 实现：调用 Gemini 列表接口，去掉 models/ 前缀，映射为 OpenAI 形状

9) 基础设施与适配
- 通用 Fetch 处理器：src/worker.mjs
- Node 适配：node.mjs（@whatwg-node/server）
- Deno 适配：deno.mjs（Deno.serve）
- Bun 适配：bun.mjs（Bun.serve）
- Netlify：netlify/functions 与 netlify/edge-functions
- Vercel Edge：api/handler.mjs（runtime: edge，并配置了可用区域）

10) 其他
- 错误处理：统一转化为合适的 HTTP 状态与文本
- CORS 预检：handleOPTIONS，允许所有方法与头部
- 公共资源：public/empty.html（保持静态目录存在）

## 典型用法
- 在第三方工具中将 OpenAI Base URL 指向你部署出来的 /v1，如：
  - https://your-app.example.com/v1
- 在该工具中，继续使用 Authorization: Bearer <你的 Gemini API Key>
- 大多数兼容 OpenAI 的 SDK/工具均可直接工作（必要时在“高级设置”里更改 API Base）

## 已知限制/未实现
- messages.name 未实现
- annotations 消息属性未实现
- logit_bias、logprobs、top_logprobs 未实现
- completions（旧版文本补全）未提供，仅提供 chat/completions
