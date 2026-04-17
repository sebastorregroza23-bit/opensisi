---
summary: "模型提供商概述，包含示例配置和 CLI 流程"
read_when:
  - 您需要按提供商划分的模型设置参考
  - 您需要模型提供商的示例配置或 CLI 入门命令
title: "模型提供商"
---

# 模型提供商

本页面介绍 **LLM/模型提供商**（不是 WhatsApp/Telegram 等聊天渠道）。
有关模型选择规则，请参阅 [/concepts/models](/concepts/models)。

## 快速规则

- 模型引用使用 `provider/model` 格式（例如：`opencode/claude-opus-4-6`）。
- 如果设置 `agents.defaults.models`，它将成为允许列表。
- CLI 辅助命令：`openclaw onboard`、`openclaw models list`、`openclaw models set <provider/model>`。
- 回退运行时规则、冷却探测和会话覆盖持久性在 [/concepts/model-failover](/concepts/model-failover) 中有详细说明。
- `models.providers.*.models[].contextWindow` 是原生模型元数据；
  `models.providers.*.models[].contextTokens` 是有效的运行时上限。
- 提供商插件可以通过 `registerProvider({ catalog })` 注入模型目录；
  OpenClaw 在写入 `models.json` 之前，会将该输出合并到 `models.providers` 中。
- 提供商清单可以声明 `providerAuthEnvVars` 和 `providerAuthAliases`，
  这样通用的基于环境的身份验证探测和提供商变体就不需要加载插件运行时。
  剩余的核心环境变量映射现在仅用于非插件/核心提供商以及一些通用优先级情况，
  例如以 Anthropic API 密钥优先的入门流程。
- 提供商插件还可以通过以下方式拥有提供商运行时行为：
  `normalizeModelId`、`normalizeTransport`、`normalizeConfig`、
  `applyNativeStreamingUsageCompat`、`resolveConfigApiKey`、
  `resolveSyntheticAuth`、`shouldDeferSyntheticProfileAuth`、
  `resolveDynamicModel`、`prepareDynamicModel`、
  `normalizeResolvedModel`、`contributeResolvedModelCompat`、
  `capabilities`、`normalizeToolSchemas`、
  `inspectToolSchemas`、`resolveReasoningOutputMode`、
  `prepareExtraParams`、`createStreamFn`、`wrapStreamFn`、
  `resolveTransportTurnState`、`resolveWebSocketSessionPolicy`、
  `createEmbeddingProvider`、`formatApiKey`、`refreshOAuth`、
  `buildAuthDoctorHint`、
  `matchesContextOverflowError`、`classifyFailoverReason`、
  `isCacheTtlEligible`、`buildMissingAuthMessage`、`suppressBuiltInModel`、
  `augmentModelCatalog`、`isBinaryThinking`、`supportsXHighThinking`、
  `resolveDefaultThinkingLevel`、`applyConfigDefaults`、`isModernModelRef`、
  `prepareRuntimeAuth`、`resolveUsageAuth`、`fetchUsageSnapshot` 和
  `onModelSelected`。
- 注意：提供商运行时 `capabilities` 是共享的运行器元数据（提供商系列、
  转录/工具特性、传输/缓存提示）。它与 [公共能力模型](/plugins/architecture#public-capability-model) 不同，
  后者描述了插件注册的内容（文本推理、语音等）。
- 捆绑的 `codex` 提供商与捆绑的 Codex 代理工具配对。
  当您需要 Codex 拥有的登录、模型发现、原生线程恢复和应用服务器执行时，使用 `codex/gpt-*`。
  普通的 `openai/gpt-*` 引用继续使用 OpenAI 提供商和正常的 OpenClaw 提供商传输。
  Codex 专用部署可以通过 `agents.defaults.embeddedHarness.fallback: "none"` 禁用自动 PI 回退；
  请参阅 [Codex 工具](/plugins/codex-harness)。

## 插件拥有的提供商行为

提供商插件现在可以拥有大多数提供商特定的逻辑，而 OpenClaw 保留通用推理循环。

典型分工：

- `auth[].run` / `auth[].runNonInteractive`：提供商拥有 `openclaw onboard`、`openclaw models auth` 和无头设置的入门/登录流程
- `wizard.setup` / `wizard.modelPicker`：提供商拥有身份验证选择标签、
  旧版别名、入门允许列表提示以及入门/模型选择器中的设置条目
- `catalog`：提供商出现在 `models.providers` 中
- `normalizeModelId`：提供商在查找或规范化之前标准化旧版/预览模型 ID
- `normalizeTransport`：提供商在通用模型组装之前标准化传输系列 `api` / `baseUrl`；
  OpenClaw 首先检查匹配的提供商，然后检查其他具有钩子能力的提供商插件，直到有一个实际更改传输
- `normalizeConfig`：提供商在运行时使用之前标准化 `models.providers.<id>` 配置；
  OpenClaw 首先检查匹配的提供商，然后检查其他具有钩子能力的提供商插件，直到有一个实际更改配置。
  如果没有提供商钩子重写配置，捆绑的 Google 系列助手仍然会标准化支持的 Google 提供商条目。
- `applyNativeStreamingUsageCompat`：提供商为配置提供商应用端点驱动的原生流式使用兼容性重写
- `resolveConfigApiKey`：提供商解决配置提供商的环境标记身份验证，无需强制加载完整的运行时身份验证。
  `amazon-bedrock` 在这里也有内置的 AWS 环境标记解析器，
  即使 Bedrock 运行时身份验证使用 AWS SDK 默认链。
- `resolveSyntheticAuth`：提供商可以暴露本地/自托管或其他基于配置的身份验证可用性，而不持久化明文密钥
- `shouldDeferSyntheticProfileAuth`：提供商可以将存储的合成配置文件占位符标记为优先级低于环境/配置支持的身份验证
- `resolveDynamicModel`：提供商接受尚未在本地静态目录中存在的模型 ID
- `prepareDynamicModel`：提供商在重试动态解析之前需要元数据刷新
- `normalizeResolvedModel`：提供商需要传输或基本 URL 重写
- `contributeResolvedModelCompat`：提供商为其供应商模型贡献兼容性标志，即使它们通过另一个兼容的传输到达
- `capabilities`：提供商发布转录/工具/提供商系列特性
- `normalizeToolSchemas`：提供商在嵌入式运行器看到工具模式之前清理它们
- `inspectToolSchemas`：提供商在标准化后显示传输特定的模式警告
- `resolveReasoningOutputMode`：提供商选择原生与标记的推理输出合约
- `prepareExtraParams`：提供商默认或标准化每个模型的请求参数
- `createStreamFn`：提供商将正常流路径替换为完全自定义的传输
- `wrapStreamFn`：提供商应用请求头/正文/模型兼容性包装器
- `resolveTransportTurnState`：提供商提供每轮原生传输头或元数据
- `resolveWebSocketSessionPolicy`：提供商提供原生 WebSocket 会话头或会话冷却策略
- `createEmbeddingProvider`：当内存嵌入行为属于提供商插件而不是核心嵌入总机时，提供商拥有该行为
- `formatApiKey`：提供商将存储的身份验证配置文件格式化为传输所需的运行时 `apiKey` 字符串
- `refreshOAuth`：当共享的 `pi-ai` 刷新器不足时，提供商拥有 OAuth 刷新
- `buildAuthDoctorHint`：当 OAuth 刷新失败时，提供商附加修复指导
- `matchesContextOverflowError`：提供商识别通用启发式会错过的提供商特定上下文窗口溢出错误
- `classifyFailoverReason`：提供商将提供商特定的原始传输/API 错误映射到故障转移原因，如速率限制或过载
- `isCacheTtlEligible`：提供商决定哪些上游模型 ID 支持提示缓存 TTL
- `buildMissingAuthMessage`：提供商将通用身份验证存储错误替换为提供商特定的恢复提示
- `suppressBuiltInModel`：提供商隐藏过时的上游行，并可以为直接解析失败返回供应商拥有的错误
- `augmentModelCatalog`：提供商在发现和配置合并后附加合成/最终目录行
- `isBinaryThinking`：提供商拥有二进制开/关思考 UX
- `supportsXHighThinking`：提供商选择将模型加入 `xhigh`
- `resolveDefaultThinkingLevel`：提供商拥有模型系列的默认 `/think` 策略
- `applyConfigDefaults`：提供商在基于身份验证模式、环境或模型系列的配置实现期间应用提供商特定的全局默认值
- `isModernModelRef`：提供商拥有实时/冒烟首选模型匹配
- `prepareRuntimeAuth`：提供商将配置的凭据转换为短期运行时令牌
- `resolveUsageAuth`：提供商为 `/usage` 和相关状态/报告表面解析使用/配额凭据
- `fetchUsageSnapshot`：提供商拥有使用端点获取/解析，而核心仍然拥有摘要外壳和格式
- `onModelSelected`：提供商运行选择后副作用，如遥测或提供商拥有的会话记账

当前捆绑示例：

- `anthropic`：Claude 4.6 前向兼容回退、身份验证修复提示、使用端点获取、缓存 TTL/提供商系列元数据，以及身份验证感知的全局配置默认值
- `amazon-bedrock`：提供商拥有的上下文溢出匹配和故障转移原因分类，用于 Bedrock 特定的节流/未就绪错误，
  以及用于 Anthropic 流量上 Claude 专用重放策略保护的共享 `anthropic-by-model` 重放系列
- `anthropic-vertex`：Anthropic 消息流量上的 Claude 专用重放策略保护
- `openrouter`：传递模型 ID、请求包装器、提供商能力提示、代理 Gemini 流量上的 Gemini 思考签名清理、
  通过 `openrouter-thinking` 流系列的代理推理注入、路由元数据转发和缓存 TTL 策略
- `github-copilot`：入门/设备登录、前向兼容模型回退、Claude 思考转录提示、运行时令牌交换和使用端点获取
- `openai`：GPT-5.4 前向兼容回退、直接 OpenAI 传输标准化、Codex 感知的缺失身份验证提示、
  Spark 抑制、合成 OpenAI/Codex 目录行、思考/实时模型策略、使用令牌别名标准化（`input` / `output` 和 `prompt` / `completion` 系列）、
  用于原生 OpenAI/Codex 包装器的共享 `openai-responses-defaults` 流系列、
  提供商系列元数据、`gpt-image-1` 的捆绑图像生成提供商注册，以及 `sora-2` 的捆绑视频生成提供商注册
- `google` 和 `google-gemini-cli`：Gemini 3.1 前向兼容回退、
  原生 Gemini 重放验证、引导重放清理、标记推理输出模式、现代模型匹配、
  Gemini 图像预览模型的捆绑图像生成提供商注册，以及 Veo 模型的捆绑视频生成提供商注册；
  Gemini CLI OAuth 还拥有身份验证配置文件令牌格式、使用令牌解析和使用表面的配额端点获取
- `moonshot`：共享传输、插件拥有的思考负载标准化
- `kilocode`：共享传输、插件拥有的请求头、推理负载标准化、
  代理 Gemini 思考签名清理和缓存 TTL 策略
- `zai`：GLM-5 前向兼容回退、`tool_stream` 默认值、缓存 TTL 策略、
  二进制思考/实时模型策略，以及使用身份验证 + 配额获取；
  未知的 `glm-5*` ID 从捆绑的 `glm-4.7` 模板合成
- `xai`：原生 Responses 传输标准化、Grok 快速变体的 `/fast` 别名重写、
  默认 `tool_stream`、xAI 特定的工具模式 / 推理负载清理，以及 `grok-imagine-video` 的捆绑视频生成提供商注册
- `mistral`：插件拥有的能力元数据
- `opencode` 和 `opencode-go`：插件拥有的能力元数据加上代理 Gemini 思考签名清理
- `alibaba`：直接 Wan 模型引用（如 `alibaba/wan2.6-t2v`）的插件拥有的视频生成目录
- `byteplus`：插件拥有的目录加上 Seedance 文本到视频/图像到视频模型的捆绑视频生成提供商注册
- `fal`：托管第三方图像生成提供商注册，用于 FLUX 图像模型，加上托管第三方视频模型的捆绑视频生成提供商注册
- `cloudflare-ai-gateway`、`huggingface`、`kimi`、`nvidia`、`qianfan`、
  `stepfun`、`synthetic`、`venice`、`vercel-ai-gateway` 和 `volcengine`：
  仅插件拥有的目录
- `qwen`：文本模型的插件拥有的目录加上共享的媒体理解和视频生成提供商注册，用于其多模态表面；
  Qwen 视频生成使用标准 DashScope 视频端点和捆绑的 Wan 模型，如 `wan2.6-t2v` 和 `wan2.7-r2v`
- `runway`：原生 Runway 基于任务的模型（如 `gen4.5`）的插件拥有的视频生成提供商注册
- `minimax`：插件拥有的目录、Hailuo 视频模型的捆绑视频生成提供商注册、
  `image-01` 的捆绑图像生成提供商注册、混合 Anthropic/OpenAI 重放策略选择，以及使用身份验证/快照逻辑
- `together`：插件拥有的目录加上 Wan 视频模型的捆绑视频生成提供商注册
- `xiaomi`：插件拥有的目录加上使用身份验证/快照逻辑

捆绑的 `openai` 插件现在拥有两个提供商 ID：`openai` 和 `openai-codex`。

这涵盖了仍然适合 OpenClaw 正常传输的提供商。
需要完全自定义请求执行器的提供商是一个单独的、更深层次的扩展表面。

## API 密钥轮换

- 支持选定提供商的通用提供商轮换。
- 通过以下方式配置多个密钥：
  - `OPENCLAW_LIVE_<PROVIDER>_KEY`（单个实时覆盖，最高优先级）
  - `<PROVIDER>_API_KEYS`（逗号或分号分隔的列表）
  - `<PROVIDER>_API_KEY`（主密钥）
  - `<PROVIDER>_API_KEY_*`（编号列表，例如 `<PROVIDER>_API_KEY_1`）
- 对于 Google 提供商，`GOOGLE_API_KEY` 也作为回退包含在内。
- 密钥选择顺序保留优先级并对值进行去重。
- 只有在速率限制响应时才会使用下一个密钥重试请求（例如 `429`、`rate_limit`、`quota`、`resource exhausted`、
  `Too many concurrent requests`、`ThrottlingException`、`concurrency limit reached`、
  `workers_ai ... quota limit exceeded` 或周期性使用限制消息）。
- 非速率限制失败会立即失败；不尝试密钥轮换。
- 当所有候选密钥都失败时，最终错误从最后一次尝试返回。

## 内置提供商（pi-ai 目录）

OpenClaw 随附 pi‑ai 目录。这些提供商不需要 **任何** `models.providers` 配置；只需设置身份验证并选择模型。

### OpenAI

- 提供商：`openai`
- 身份验证：`OPENAI_API_KEY`
- 可选轮换：`OPENAI_API_KEYS`、`OPENAI_API_KEY_1`、`OPENAI_API_KEY_2`，加上 `OPENCLAW_LIVE_OPENAI_KEY`（单个覆盖）
- 示例模型：`openai/gpt-5.4`、`openai/gpt-5.4-pro`
- CLI：`openclaw onboard --auth-choice openai-api-key`
- 默认传输是 `auto`（WebSocket 优先，SSE 回退）
- 通过 `agents.defaults.models["openai/<model>"].params.transport` 覆盖每个模型（`"sse"`、`"websocket"` 或 `"auto"`）
- OpenAI Responses WebSocket 预热默认通过 `params.openaiWsWarmup` 启用（`true`/`false`）
- OpenAI 优先级处理可以通过 `agents.defaults.models["openai/<model>"].params.serviceTier` 启用
- `/fast` 和 `params.fastMode` 将直接 `openai/*` Responses 请求映射到 `api.openai.com` 上的 `service_tier=priority`
- 当您想要显式层级而不是共享的 `/fast` 切换时，使用 `params.serviceTier`
- 隐藏的 OpenClaw 归因头（`originator`、`version`、`User-Agent`）仅适用于到 `api.openai.com` 的原生 OpenAI 流量，
  不适用于通用 OpenAI 兼容代理
- 原生 OpenAI 路由还保留 Responses `store`、提示缓存提示和 OpenAI 推理兼容负载塑造；
  代理路由不保留
- `openai/gpt-5.3-codex-spark` 在 OpenClaw 中被有意抑制，因为实时 OpenAI API 会拒绝它；
  Spark 被视为仅限 Codex

```json5
{
  agents: { defaults: { model: { primary: "openai/gpt-5.4" } } },
}
```

### Anthropic

- 提供商：`anthropic`
- 身份验证：`ANTHROPIC_API_KEY`
- 可选轮换：`ANTHROPIC_API_KEYS`、`ANTHROPIC_API_KEY_1`、`ANTHROPIC_API_KEY_2`，加上 `OPENCLAW_LIVE_ANTHROPIC_KEY`（单个覆盖）
- 示例模型：`anthropic/claude-opus-4-6`
- CLI：`openclaw onboard --auth-choice apiKey`
- 直接公共 Anthropic 请求支持共享的 `/fast` 切换和 `params.fastMode`，包括发送到 `api.anthropic.com` 的 API 密钥和 OAuth 认证流量；
  OpenClaw 将其映射到 Anthropic `service_tier`（`auto` 与 `standard_only`）
- Anthropic 注意：Anthropic 工作人员告诉我们，OpenClaw 风格的 Claude CLI 使用再次被允许，
  因此 OpenClaw 将 Claude CLI 重用和 `claude -p` 使用视为对此集成的认可，
  除非 Anthropic 发布新政策。
- Anthropic 设置令牌仍然作为受支持的 OpenClaw 令牌路径可用，
  但 OpenClaw 现在在可用时首选 Claude CLI 重用和 `claude -p`。

```json5
{
  agents: { defaults: { model: { primary: "anthropic/claude-opus-4-6" } } },
}
```

### OpenAI Code（Codex）

- 提供商：`openai-codex`
- 身份验证：OAuth（ChatGPT）
- 示例模型：`openai-codex/gpt-5.4`
- CLI：`openclaw onboard --auth-choice openai-codex` 或 `openclaw models auth login --provider openai-codex`
- 默认传输是 `auto`（WebSocket 优先，SSE 回退）
- 通过 `agents.defaults.models["openai-codex/<model>"].params.transport` 覆盖每个模型（`"sse"`、`"websocket"` 或 `"auto"`）
- `params.serviceTier` 也在原生 Codex Responses 请求（`chatgpt.com/backend-api`）上转发
- 隐藏的 OpenClaw 归因头（`originator`、`version`、`User-Agent`）仅附加在到 `chatgpt.com/backend-api` 的原生 Codex 流量上，
  不适用于通用 OpenAI 兼容代理
- 与直接 `openai/*` 共享相同的 `/fast` 切换和 `params.fastMode` 配置；
  OpenClaw 将其映射到 `service_tier=priority`
- 当 Codex OAuth 目录公开时，`openai-codex/gpt-5.3-codex-spark` 仍然可用；取决于权限
- `openai-codex/gpt-5.4` 保持原生 `contextWindow = 1050000` 和默认运行时 `contextTokens = 272000`；
  使用 `models.providers.openai-codex.models[].contextTokens` 覆盖运行时上限
- 政策说明：OpenAI Codex OAuth 明确支持外部工具/工作流，如 OpenClaw。

```json5
{
  agents: { defaults: { model: { primary: "openai-codex/gpt-5.4" } } },
}
```

```json5
{
  models: {
    providers: {
      "openai-codex": {
        models: [{ id: "gpt-5.4", contextTokens: 160000 }],
      },
    },
  },
}
```

### 其他订阅式托管选项

- [Qwen Cloud](/providers/qwen)：Qwen Cloud 提供商表面加上阿里巴巴 DashScope 和 Coding Plan 端点映射
- [MiniMax](/providers/minimax)：MiniMax Coding Plan OAuth 或 API 密钥访问
- [GLM Models](/providers/glm)：Z.AI Coding Plan 或通用 API 端点

### OpenCode

- 身份验证：`OPENCODE_API_KEY`（或 `OPENCODE_ZEN_API_KEY`）
- Zen 运行时提供商：`opencode`
- Go 运行时提供商：`opencode-go`
- 示例模型：`opencode/claude-opus-4-6`、`opencode-go/kimi-k2.5`
- CLI：`openclaw onboard --auth-choice opencode-zen` 或 `openclaw onboard --auth-choice opencode-go`

```json5
{
  agents: { defaults: { model: { primary: "opencode/claude-opus-4-6" } } },
}
```

### Google Gemini（API 密钥）

- 提供商：`google`
- 身份验证：`GEMINI_API_KEY`
- 可选轮换：`GEMINI_API_KEYS`、`GEMINI_API_KEY_1`、`GEMINI_API_KEY_2`、`GOOGLE_API_KEY` 回退，
  以及 `OPENCLAW_LIVE_GEMINI_KEY`（单个覆盖）
- 示例模型：`google/gemini-3.1-pro-preview`、`google/gemini-3-flash-preview`
- 兼容性：使用 `google/gemini-3.1-flash-preview` 的旧版 OpenClaw 配置被标准化为 `google/gemini-3-flash-preview`
- CLI：`openclaw onboard --auth-choice gemini-api-key`
- 直接 Gemini 运行还接受 `agents.defaults.models["google/<model>"].params.cachedContent`
  （或旧版 `cached_content`）来转发提供商原生的 `cachedContents/...` 句柄；
  Gemini 缓存命中显示为 OpenClaw `cacheRead`

### Google Vertex 和 Gemini CLI

- 提供商：`google-vertex`、`google-gemini-cli`
- 身份验证：Vertex 使用 gcloud ADC；Gemini CLI 使用其 OAuth 流程
- 警告：OpenClaw 中的 Gemini CLI OAuth 是非官方集成。一些用户报告在使用第三方客户端后 Google 账户受到限制。
  请查看 Google 条款，如果选择继续，请使用非关键账户。
- Gemini CLI OAuth 作为捆绑 `google` 插件的一部分提供。
  - 首先安装 Gemini CLI：
    - `brew install gemini-cli`
    - 或 `npm install -g @google/gemini-cli`
  - 启用：`openclaw plugins enable google`
  - 登录：`openclaw models auth login --provider google-gemini-cli --set-default`
  - 默认模型：`google-gemini-cli/gemini-3-flash-preview`
  - 注意：您**不要**将客户端 ID 或密钥粘贴到 `openclaw.json` 中。
    CLI 登录流程将令牌存储在网关主机上的身份验证配置文件中。
  - 如果登录后请求失败，请在网关主机上设置 `GOOGLE_CLOUD_PROJECT` 或 `GOOGLE_CLOUD_PROJECT_ID`。
  - Gemini CLI JSON 回复从 `response` 解析；使用回退到 `stats`，`stats.cached` 被标准化为 OpenClaw `cacheRead`。

### Z.AI（GLM）

- 提供商：`zai`
- 身份验证：`ZAI_API_KEY`
- 示例模型：`zai/glm-5.1`
- CLI：`openclaw onboard --auth-choice zai-api-key`
  - 别名：`z.ai/*` 和 `z-ai/*` 标准化为 `zai/*`
  - `zai-api-key` 自动检测匹配的 Z.AI 端点；`zai-coding-global`、`zai-coding-cn`、`zai-global` 和 `zai-cn` 强制使用特定表面

### Vercel AI Gateway

- 提供商：`vercel-ai-gateway`
- 身份验证：`AI_GATEWAY_API_KEY`
- 示例模型：`vercel-ai-gateway/anthropic/claude-opus-4.6`
- CLI：`openclaw onboard --auth-choice ai-gateway-api-key`

### Kilo Gateway

- 提供商：`kilocode`
- 身份验证：`KILOCODE_API_KEY`
- 示例模型：`kilocode/kilo/auto`
- CLI：`openclaw onboard --auth-choice kilocode-api-key`
- 基本 URL：`https://api.kilo.ai/api/gateway/`
- 静态回退目录提供 `kilocode/kilo/auto`；
  实时 `https://api.kilo.ai/api/gateway/models` 发现可以进一步扩展运行时目录。
- `kilocode/kilo/auto` 背后的确切上游路由由 Kilo Gateway 拥有，而不是在 OpenClaw 中硬编码。

有关设置详细信息，请参阅 [/providers/kilocode](/providers/kilocode)。

### 其他捆绑提供商插件

- OpenRouter：`openrouter`（`OPENROUTER_API_KEY`）
- 示例模型：`openrouter/auto`
- 只有当请求实际针对 `openrouter.ai` 时，OpenClaw 才会应用 OpenRouter 记录的应用归因头
- OpenRouter 特定的 Anthropic `cache_control` 标记同样仅限于已验证的 OpenRouter 路由，
  而不是任意代理 URL
- OpenRouter 仍然使用代理风格的 OpenAI 兼容路径，
  因此原生 OpenAI 专用请求塑造（`serviceTier`、Responses `store`、
  提示缓存提示、OpenAI 推理兼容负载）不会被转发
- Gemini 支持的 OpenRouter 引用仅保持代理 Gemini 思考签名清理；
  原生 Gemini 重放验证和引导重写保持关闭
- Kilo Gateway：`kilocode`（`KILOCODE_API_KEY`）
- 示例模型：`kilocode/kilo/auto`
- Gemini 支持的 Kilo 引用保持相同的代理 Gemini 思考签名清理路径；
  `kilocode/kilo/auto` 和其他不支持代理推理的提示跳过代理推理注入
- MiniMax：`minimax`（API 密钥）和 `minimax-portal`（OAuth）
- 身份验证：`minimax` 使用 `MINIMAX_API_KEY`；`minimax-portal` 使用 `MINIMAX_OAUTH_TOKEN` 或 `MINIMAX_API_KEY`
- 示例模型：`minimax/MiniMax-M2.7` 或 `minimax-portal/MiniMax-M2.7`
- MiniMax 入门/API 密钥设置写入带有 `input: ["text", "image"]` 的显式 M2.7 模型定义；
  捆绑的提供商目录在该提供商配置实现之前保持聊天引用仅文本
- Moonshot：`moonshot`（`MOONSHOT_API_KEY`）
- 示例模型：`moonshot/kimi-k2.5`
- Kimi Coding：`kimi`（`KIMI_API_KEY` 或 `KIMICODE_API_KEY`）
- 示例模型：`kimi/kimi-code`
- Qianfan：`qianfan`（`QIANFAN_API_KEY`）
- 示例模型：`qianfan/deepseek-v3.2`
- Qwen Cloud：`qwen`（`QWEN_API_KEY`、`MODELSTUDIO_API_KEY` 或 `DASHSCOPE_API_KEY`）
- 示例模型：`qwen/qwen3.5-plus`
- NVIDIA：`nvidia`（`NVIDIA_API_KEY`）
- 示例模型：`nvidia/nvidia/llama-3.1-nemotron-70b-instruct`
- StepFun：`stepfun` / `stepfun-plan`（`STEPFUN_API_KEY`）
- 示例模型：`stepfun/step-3.5-flash`、`stepfun-plan/step-3.5-flash-2603`
- Together：`together`（`TOGETHER_API_KEY`）
- 示例模型：`together/moonshotai/Kimi-K2.5`
- Venice：`venice`（`VENICE_API_KEY`）
- Xiaomi：`xiaomi`（`XIAOMI_API_KEY`）
- 示例模型：`xiaomi/mimo-v2-flash`
- Vercel AI Gateway：`vercel-ai-gateway`（`AI_GATEWAY_API_KEY`）
- Hugging Face Inference：`huggingface`（`HUGGINGFACE_HUB_TOKEN` 或 `HF_TOKEN`）
- Cloudflare AI Gateway：`cloudflare-ai-gateway`（`CLOUDFLARE_AI_GATEWAY_API_KEY`）
- Volcengine：`volcengine`（`VOLCANO_ENGINE_API_KEY`）
- 示例模型：`volcengine-plan/ark-code-latest`
- BytePlus：`byteplus`（`BYTEPLUS_API_KEY`）
- 示例模型：`byteplus-plan/ark-code-latest`
- xAI：`xai`（`XAI_API_KEY`）
  - 原生捆绑 xAI 请求使用 xAI Responses 路径
  - `/fast` 或 `params.fastMode: true` 将 `grok-3`、`grok-3-mini`、
    `grok-4` 和 `grok-4-0709` 重写为它们的 `*-fast` 变体
  - `tool_stream` 默认开启；
    将 `agents.defaults.models["xai/<model>"].params.tool_stream` 设置为 `false` 以禁用它
- Mistral：`mistral`（`MISTRAL_API_KEY`）
- 示例模型：`mistral/mistral-large-latest`
- CLI：`openclaw onboard --auth-choice mistral-api-key`
- Groq：`groq`（`GROQ_API_KEY`）
- Cerebras：`cerebras`（`CEREBRAS_API_KEY`）
  - Cerebras 上的 GLM 模型使用 ID `zai-glm-4.7` 和 `zai-glm-4.6`。
  - OpenAI 兼容的基本 URL：`https://api.cerebras.ai/v1`。
- GitHub Copilot：`github-copilot`（`COPILOT_GITHUB_TOKEN` / `GH_TOKEN` / `GITHUB_TOKEN`）
- Hugging Face Inference 示例模型：`huggingface/deepseek-ai/DeepSeek-R1`；
  CLI：`openclaw onboard --auth-choice huggingface-api-key`。
  请参阅 [Hugging Face (Inference)](/providers/huggingface)。

## 通过 `models.providers` 的提供商（自定义/基本 URL）

使用 `models.providers`（或 `models.json`）添加**自定义**提供商或
OpenAI/Anthropic 兼容的代理。

下面的许多捆绑提供商插件已经发布了默认目录。
仅当您想要覆盖默认基本 URL、头或模型列表时，才使用显式 `models.providers.<id>` 条目。

### Moonshot AI（Kimi）

Moonshot 作为捆绑提供商插件提供。默认使用内置提供商，
仅当需要覆盖基本 URL 或模型元数据时，才添加显式 `models.providers.moonshot` 条目：

- 提供商：`moonshot`
- 身份验证：`MOONSHOT_API_KEY`
- 示例模型：`moonshot/kimi-k2.5`
- CLI：`openclaw onboard --auth-choice moonshot-api-key` 或 `openclaw onboard --auth-choice moonshot-api-key-cn`

Kimi K2 模型 ID：

[//]: # "moonshot-kimi-k2-model-refs:start"

- `moonshot/kimi-k2.5`
- `moonshot/kimi-k2-thinking`
- `moonshot/kimi-k2-thinking-turbo`
- `moonshot/kimi-k2-turbo`

[//]: # "moonshot-kimi-k2-model-refs:end"

```json5
{
  agents: {
    defaults: { model: { primary: "moonshot/kimi-k2.5" } },
  },
  models: {
    mode: "merge",
    providers: {
      moonshot: {
        baseUrl: "https://api.moonshot.ai/v1",
        apiKey: "${MOONSHOT_API_KEY}",
        api: "openai-completions",
        models: [{ id: "kimi-k2.5", name: "Kimi K2.5" }],
      },
    },
  },
}
```

### Kimi Coding

Kimi Coding 使用 Moonshot AI 的 Anthropic 兼容端点：

- 提供商：`kimi`
- 身份验证：`KIMI_API_KEY`
- 示例模型：`kimi/kimi-code`

```json5
{
  env: { KIMI_API_KEY: "sk-..." },
  agents: {
    defaults: { model: { primary: "kimi/kimi-code" } },
  },
}
```

旧版 `kimi/k2p5` 仍然作为兼容模型 ID 被接受。

### Volcano Engine（豆包）

Volcano Engine（火山引擎）在中国提供对豆包和其他模型的访问。

- 提供商：`volcengine`（编码：`volcengine-plan`）
- 身份验证：`VOLCANO_ENGINE_API_KEY`
- 示例模型：`volcengine-plan/ark-code-latest`
- CLI：`openclaw onboard --auth-choice volcengine-api-key`

```json5
{
  agents: {
    defaults: { model: { primary: "volcengine-plan/ark-code-latest" } },
  },
}
```

入门默认为编码表面，但同时注册了通用 `volcengine/*` 目录。

在入门/配置模型选择器中，Volcengine 身份验证选择同时优先考虑 `volcengine/*` 和 `volcengine-plan/*` 行。
如果这些模型尚未加载，OpenClaw 会回退到未过滤的目录，而不是显示空的提供商范围选择器。

可用模型：

- `volcengine/doubao-seed-1-8-251228`（豆包 Seed 1.8）
- `volcengine/doubao-seed-code-preview-251028`
- `volcengine/kimi-k2-5-260127`（Kimi K2.5）
- `volcengine/glm-4-7-251222`（GLM 4.7）
- `volcengine/deepseek-v3-2-251201`（DeepSeek V3.2 128K）

编码模型（`volcengine-plan`）：

- `volcengine-plan/ark-code-latest`
- `volcengine-plan/doubao-seed-code`
- `volcengine-plan/kimi-k2.5`
- `volcengine-plan/kimi-k2-thinking`
- `volcengine-plan/glm-4.7`

### BytePlus（国际）

BytePlus ARK 为国际用户提供与 Volcano Engine 相同的模型访问。

- 提供商：`byteplus`（编码：`byteplus-plan`）
- 身份验证：`BYTEPLUS_API_KEY`
- 示例模型：`byteplus-plan/ark-code-latest`
- CLI：`openclaw onboard --auth-choice byteplus-api-key`

```json5
{
  agents: {
    defaults: { model: { primary: "byteplus-plan/ark-code-latest" } },
  },
}
```

入门默认为编码表面，但同时注册了通用 `byteplus/*` 目录。

在入门/配置模型选择器中，BytePlus 身份验证选择同时优先考虑 `byteplus/*` 和 `byteplus-plan/*` 行。
如果这些模型尚未加载，OpenClaw 会回退到未过滤的目录，而不是显示空的提供商范围选择器。

可用模型：

- `byteplus/seed-1-8-251228`（Seed 1.8）
- `byteplus/kimi-k2-5-260127`（Kimi K2.5）
- `byteplus/glm-4-7-251222`（GLM 4.7）

编码模型（`byteplus-plan`）：

- `byteplus-plan/ark-code-latest`
- `byteplus-plan/doubao-seed-code`
- `byteplus-plan/kimi-k2.5`
- `byteplus-plan/kimi-k2-thinking`
- `byteplus-plan/glm-4.7`

### Synthetic

Synthetic 在 `synthetic` 提供商后面提供 Anthropic 兼容模型：

- 提供商：`synthetic`
- 身份验证：`SYNTHETIC_API_KEY`
- 示例模型：`synthetic/hf:MiniMaxAI/MiniMax-M2.5`
- CLI：`openclaw onboard --auth-choice synthetic-api-key`

```json5
{
  agents: {
    defaults: { model: { primary: "synthetic/hf:MiniMaxAI/MiniMax-M2.5" } },
  },
  models: {
    mode: "merge",
    providers: {
      synthetic: {
        baseUrl: "https://api.synthetic.new/anthropic",
        apiKey: "${SYNTHETIC_API_KEY}",
        api: "anthropic-messages",
        models: [{ id: "hf:MiniMaxAI/MiniMax-M2.5", name: "MiniMax M2.5" }],
      },
    },
  },
}
```

### MiniMax

MiniMax 通过 `models.providers` 配置，因为它使用自定义端点：

- MiniMax OAuth（全球）：`--auth-choice minimax-global-oauth`
- MiniMax OAuth（中国）：`--auth-choice minimax-cn-oauth`
- MiniMax API 密钥（全球）：`--auth-choice minimax-global-api`
- MiniMax API 密钥（中国）：`--auth-choice minimax-cn-api`
- 身份验证：`minimax` 使用 `MINIMAX_API_KEY`；
  `minimax-portal` 使用 `MINIMAX_OAUTH_TOKEN` 或 `MINIMAX_API_KEY`

有关设置详细信息、模型选项和配置片段，请参阅 [/providers/minimax](/providers/minimax)。

在 MiniMax 的 Anthropic 兼容流路径上，OpenClaw 默认禁用思考，除非您明确设置它，
并且 `/fast on` 将 `MiniMax-M2.7` 重写为 `MiniMax-M2.7-highspeed`。

插件拥有的能力分工：

- 文本/聊天默认为 `minimax/MiniMax-M2.7`
- 图像生成是 `minimax/image-01` 或 `minimax-portal/image-01`
- 图像理解是两个 MiniMax 身份验证路径上的插件拥有的 `MiniMax-VL-01`
- 网络搜索保持在提供商 ID `minimax` 上

### LM Studio

LM Studio 作为使用原生 API 的捆绑提供商插件提供：

- 提供商：`lmstudio`
- 身份验证：`LM_API_TOKEN`
- 默认推理基本 URL：`http://localhost:1234/v1`

然后设置模型（替换为 `http://localhost:1234/api/v1/models` 返回的 ID 之一）：

```json5
{
  agents: {
    defaults: { model: { primary: "lmstudio/openai/gpt-oss-20b" } },
  },
}
```

OpenClaw 使用 LM Studio 的原生 `/api/v1/models` 和 `/api/v1/models/load` 进行发现 + 自动加载，
默认使用 `/v1/chat/completions` 进行推理。
有关设置和故障排除，请参阅 [/providers/lmstudio](/providers/lmstudio)。

### Ollama

Ollama 作为捆绑提供商插件提供，并使用 Ollama 的原生 API：

- 提供商：`ollama`
- 身份验证：无需（本地服务器）
- 示例模型：`ollama/llama3.3`
- 安装：[https://ollama.com/download](https://ollama.com/download)

```bash
# 安装 Ollama，然后拉取模型：
ollama pull llama3.3
```

```json5
{
  agents: {
    defaults: { model: { primary: "ollama/llama3.3" } },
  },
}
```

当您使用 `OLLAMA_API_KEY` 选择加入时，Ollama 在本地 `http://127.0.0.1:11434` 被检测到，
捆绑的提供商插件将 Ollama 直接添加到 `openclaw onboard` 和模型选择器中。
有关入门、云/本地模式和自定义配置，请参阅 [/providers/ollama](/providers/ollama)。

### vLLM

vLLM 作为本地/自托管 OpenAI 兼容服务器的捆绑提供商插件提供：

- 提供商：`vllm`
- 身份验证：可选（取决于您的服务器）
- 默认基本 URL：`http://127.0.0.1:8000/v1`

要在本地选择加入自动发现（如果您的服务器不强制执行身份验证，任何值都有效）：

```bash
export VLLM_API_KEY="vllm-local"
```

然后设置模型（替换为 `/v1/models` 返回的 ID 之一）：

```json5
{
  agents: {
    defaults: { model: { primary: "vllm/your-model-id" } },
  },
}
```

有关详细信息，请参阅 [/providers/vllm](/providers/vllm)。

### SGLang

SGLang 作为快速自托管 OpenAI 兼容服务器的捆绑提供商插件提供：

- 提供商：`sglang`
- 身份验证：可选（取决于您的服务器）
- 默认基本 URL：`http://127.0.0.1:30000/v1`

要在本地选择加入自动发现（如果您的服务器不强制执行身份验证，任何值都有效）：

```bash
export SGLANG_API_KEY="sglang-local"
```

然后设置模型（替换为 `/v1/models` 返回的 ID 之一）：

```json5
{
  agents: {
    defaults: { model: { primary: "sglang/your-model-id" } },
  },
}
```

有关详细信息，请参阅 [/providers/sglang](/providers/sglang)。

### 本地代理（LM Studio、vLLM、LiteLLM 等）

示例（OpenAI 兼容）：

```json5
{
  agents: {
    defaults: {
      model: { primary: "lmstudio/my-local-model" },
      models: { "lmstudio/my-local-model": { alias: "Local" } },
    },
  },
  models: {
    providers: {
      lmstudio: {
        baseUrl: "http://localhost:1234/v1",
        apiKey: "${LM_API_TOKEN}",
        api: "openai-completions",
        models: [
          {
            id: "my-local-model",
            name: "Local Model",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 200000,
            maxTokens: 8192,
          },
        ],
      },
    },
  },
}
```

注意：

- 对于自定义提供商，`reasoning`、`input`、`cost`、`contextWindow` 和 `maxTokens` 是可选的。
  当省略时，OpenClaw 默认值为：
  - `reasoning: false`
  - `input: ["text"]`
  - `cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 }`
  - `contextWindow: 200000`
  - `maxTokens: 8192`
- 建议：设置与您的代理/模型限制匹配的显式值。
- 对于非原生端点（任何非空 `baseUrl`，其主机不是 `api.openai.com`）上的 `api: "openai-completions"`，
  OpenClaw 强制 `compat.supportsDeveloperRole: false`，以避免提供商对不支持的 `developer` 角色的 400 错误。
- 代理风格的 OpenAI 兼容路由也跳过原生 OpenAI 专用请求塑造：
  没有 `service_tier`，没有 Responses `store`，没有提示缓存提示，
  没有 OpenAI 推理兼容负载塑造，也没有隐藏的 OpenClaw 归因头。
- 如果 `baseUrl` 为空/省略，OpenClaw 保持默认的 OpenAI 行为（解析为 `api.openai.com`）。
- 为安全起见，显式 `compat.supportsDeveloperRole: true` 在非原生 `openai-completions` 端点上仍然被覆盖。

## CLI 示例

```bash
openclaw onboard --auth-choice opencode-zen
openclaw models set opencode/claude-opus-4-6
openclaw models list
```

另请参阅：[/gateway/configuration](/gateway/configuration) 获取完整配置示例。

## 相关

- [模型](/concepts/models) — 模型配置和别名
- [模型故障转移](/concepts/model-failover) — 回退链和重试行为
- [配置参考](/gateway/configuration-reference#agent-defaults) — 模型配置键
- [提供商](/providers) — 每个提供商的设置指南
