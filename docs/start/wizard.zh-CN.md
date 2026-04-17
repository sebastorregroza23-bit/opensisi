---
summary: "CLI 引导设置：网关、工作区、频道和技能的引导式配置"
read_when:
  - 运行或配置 CLI 引导设置
  - 在新机器上设置
title: "引导设置（CLI）"
sidebarTitle: "引导设置：CLI"
---

# 引导设置（CLI）

CLI 引导设置是在 macOS、Linux 或 Windows（通过 WSL2；强烈推荐）上设置 OpenClaw 的**推荐**方式。它通过一个引导流程配置本地网关或远程网关连接，以及频道、技能和工作区默认值。

```bash
openclaw onboard
```

<Info>
最快的首次聊天：打开控制界面（无需频道设置）。运行 `openclaw dashboard` 并在浏览器中聊天。文档：[仪表板](/web/dashboard)。
</Info>

稍后重新配置：

```bash
openclaw configure
openclaw agents add <name>
```

<Note>
`--json` 并不意味着非交互式模式。对于脚本，请使用 `--non-interactive`。
</Note>

<Tip>
CLI 引导设置包括一个网络搜索步骤，你可以选择提供商，如 Brave、DuckDuckGo、Exa、Firecrawl、Gemini、Grok、Kimi、MiniMax Search、Ollama Web Search、Perplexity、SearXNG 或 Tavily。一些提供商需要 API 密钥，而其他则无需密钥。你也可以稍后使用 `openclaw configure --section web` 进行配置。文档：[Web 工具](/tools/web)。
</Tip>

## 快速启动 vs 高级

引导设置从 **快速启动**（默认值）与 **高级**（完全控制）开始。

<Tabs>
  <Tab title="快速启动（默认）">
    - 本地网关（环回）
    - 工作区默认（或现有工作区）
    - 网关端口 **18789**
    - 网关认证 **令牌**（自动生成，即使在环回上）
    - 新本地设置的工具策略默认值：`tools.profile: "coding"`（现有显式配置文件被保留）
    - 私聊隔离默认值：本地引导设置在未设置时写入 `session.dmScope: "per-channel-peer"`。详情：[CLI 设置参考](/start/wizard-cli-reference#outputs-and-internals)
    - Tailscale 暴露 **关闭**
    - Telegram + WhatsApp 私聊默认为 **允许列表**（系统会提示你输入电话号码）
  </Tab>
  <Tab title="高级（完全控制）">
    - 暴露每一步（模式、工作区、网关、频道、守护进程、技能）。
  </Tab>
</Tabs>

## 引导设置配置内容

**本地模式（默认）** 引导你完成以下步骤：

1. **模型/认证** — 选择任何支持的提供商/认证流程（API 密钥、OAuth 或提供商特定的手动认证），包括自定义提供商（OpenAI 兼容、Anthropic 兼容或未知自动检测）。选择默认模型。
   安全说明：如果此代理将运行工具或处理 webhook/hooks 内容，首选可用的最强大的最新一代模型，并保持工具策略严格。较弱/较旧的模型更容易受到提示注入。
   对于非交互式运行，`--secret-input-mode ref` 在认证配置文件中存储基于环境的引用，而不是明文 API 密钥值。
   在非交互式 `ref` 模式下，必须设置提供商环境变量；在没有该环境变量的情况下传递内联密钥标志会快速失败。
   在交互式运行中，选择密钥引用模式允许你指向环境变量或配置的提供商引用（`file` 或 `exec`），并在保存前进行快速预验证。
   对于 Anthropic，交互式引导设置/配置提供 **Anthropic Claude CLI** 作为首选本地路径，**Anthropic API 密钥** 作为推荐的生产路径。Anthropic setup-token 仍然作为支持的令牌认证路径可用。
2. **工作区** — 代理文件的位置（默认 `~/.openclaw/workspace`）。生成引导文件。
3. **网关** — 端口、绑定地址、认证模式、Tailscale 暴露。
   在交互式令牌模式下，选择默认明文令牌存储或选择使用 SecretRef。
   非交互式令牌 SecretRef 路径：`--gateway-token-ref-env <ENV_VAR>`。
4. **频道** — 内置和捆绑的聊天频道，如 BlueBubbles、Discord、Feishu、Google Chat、Mattermost、Microsoft Teams、QQ Bot、Signal、Slack、Telegram、WhatsApp 等。
5. **守护进程** — 安装 LaunchAgent（macOS）、systemd 用户单元（Linux/WSL2）或带有每用户启动文件夹回退的原生 Windows 计划任务。
   如果令牌认证需要令牌且 `gateway.auth.token` 由 SecretRef 管理，守护进程安装会验证它，但不会将解析的令牌持久化到主管服务环境元数据中。
   如果令牌认证需要令牌且配置的令牌 SecretRef 未解析，守护进程安装会被阻止并提供可操作的指导。
   如果同时配置了 `gateway.auth.token` 和 `gateway.auth.password` 且未设置 `gateway.auth.mode`，守护进程安装会被阻止，直到明确设置模式。
6. **健康检查** — 启动网关并验证其是否运行。
7. **技能** — 安装推荐的技能和可选依赖项。

<Note>
重新运行引导设置**不会**清除任何内容，除非你明确选择 **重置**（或传递 `--reset`）。
CLI `--reset` 默认为配置、凭据和会话；使用 `--reset-scope full` 包括工作区。
如果配置无效或包含旧密钥，引导设置会要求你先运行 `openclaw doctor`。
</Note>

**远程模式** 仅配置本地客户端连接到其他地方的网关。
它**不会**在远程主机上安装或更改任何内容。

## 添加另一个代理

使用 `openclaw agents add <name>` 创建具有自己的工作区、会话和认证配置文件的单独代理。不带 `--workspace` 运行会启动引导设置。

它设置：

- `agents.list[].name`
- `agents.list[].workspace`
- `agents.list[].agentDir`

注意：

- 默认工作区遵循 `~/.openclaw/workspace-<agentId>`。
- 添加 `bindings` 以路由入站消息（引导设置可以执行此操作）。
- 非交互式标志：`--model`、`--agent-dir`、`--bind`、`--non-interactive`。

## 完整参考

有关详细的分步分解和配置输出，请参阅 [CLI 设置参考](/start/wizard-cli-reference)。
有关非交互式示例，请参阅 [CLI 自动化](/start/wizard-cli-automation)。
有关更深入的技术参考，包括 RPC 详细信息，请参阅 [引导设置参考](/reference/wizard)。

## 相关文档

- CLI 命令参考：[`openclaw onboard`](/cli/onboard)
- 引导设置概述：[引导设置概述](/start/onboarding-overview)
- macOS 应用引导设置：[引导设置](/start/onboarding)
- 代理首次运行仪式：[代理引导](/start/bootstrapping)
