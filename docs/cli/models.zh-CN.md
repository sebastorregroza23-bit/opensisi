---
summary: "`openclaw models` 的CLI参考（status/list/set/scan, 别名, 回退, 身份验证）"
read_when:
  - 你想更改默认模型或查看提供程序身份验证状态
  - 你想扫描可用的模型/提供程序并调试身份验证配置文件
title: "models"
---

# `openclaw models`

模型发现、扫描和配置（默认模型、回退、身份验证配置文件）。

相关内容：

- 提供程序+模型：[Models](/providers/models)
- 提供程序身份验证设置：[Getting started](/start/getting-started)

## 常用命令

```bash
openclaw models status
openclaw models list
openclaw models set <model-or-alias>
openclaw models scan
```

`openclaw models status`显示已解析的默认/回退加上身份验证概述。
当提供程序使用快照可用时，OAuth/API密钥状态部分包括提供程序使用窗口和配额快照。
当前使用窗口提供程序：Anthropic、GitHub Copilot、Gemini CLI、OpenAI Codex、MiniMax、Xiaomi和z.ai。使用身份验证来自提供程序特定的钩子（如果可用）；否则OpenClaw回退到来自身份验证配置文件、环境或配置的匹配OAuth/API密钥凭据。
在`--json`输出中，`auth.providers`是环境/配置/存储感知的提供程序概述，而`auth.oauth`仅为身份验证存储配置文件健康状态。
添加`--probe`以针对每个已配置的提供程序配置文件运行实时身份验证探测。
探测是真实请求（可能消耗令牌并触发速率限制）。
使用`--agent <id>`检查已配置代理的模型/身份验证状态。省略时，命令使用`OPENCLAW_AGENT_DIR`/`PI_CODING_AGENT_DIR`（如果设置），否则使用已配置的默认代理。
探测行可以来自身份验证配置文件、环境凭据或`models.json`。

注意：

- `models set <model-or-alias>`接受`provider/model`或别名。
- 模型引用通过在**第一个**`/`上分割来解析。如果模型ID包含`/`（OpenRouter风格），请包含提供程序前缀（例如：`openrouter/moonshotai/kimi-k2`）。
- 如果省略提供程序，OpenClaw首先将输入解析为别名，然后作为该确切模型ID的唯一已配置提供程序匹配，并且仅在那时才回退到已配置的默认提供程序并带有弃用警告。
  如果该提供程序不再暴露已配置的默认模型，OpenClaw回退到第一个已配置的提供程序/模型，而不是暴露过时的已删除提供程序默认值。
- `models status`可能在身份验证输出中为非秘密占位符显示`marker(<value>)`（例如`OPENAI_API_KEY`、`secretref-managed`、`minimax-oauth`、`oauth:chutes`、`ollama-local`），而不是将它们屏蔽为秘密。

### `models status`

选项：

- `--json`
- `--plain`
- `--check`（退出1=过期/缺失，2=即将过期）
- `--probe`（已配置身份验证配置文件的实时探测）
- `--probe-provider <name>`（探测一个提供程序）
- `--probe-profile <id>`（重复或逗号分隔的配置文件ID）
- `--probe-timeout <ms>`
- `--probe-concurrency <n>`
- `--probe-max-tokens <n>`
- `--agent <id>`（已配置的代理ID；覆盖`OPENCLAW_AGENT_DIR`/`PI_CODING_AGENT_DIR`）

探测状态桶：

- `ok`
- `auth`
- `rate_limit`
- `billing`
- `timeout`
- `format`
- `unknown`
- `no_model`

要预期的探测详细信息/原因代码案例：

- `excluded_by_auth_order`：存在存储的配置文件，但显式的`auth.order.<provider>`省略了它，因此探测报告排除而不是尝试它。
- `missing_credential`、`invalid_expires`、`expired`、`unresolved_ref`：配置文件存在但不符合条件/不可解析。
- `no_model`：提供程序身份验证存在，但OpenClaw无法为该提供程序解析可探测的模型候选。

## 别名+回退

```bash
openclaw models aliases list
openclaw models fallbacks list
```

## 身份验证配置文件

```bash
openclaw models auth add
openclaw models auth login --provider <id>
openclaw models auth setup-token --provider <id>
openclaw models auth paste-token
```

`models auth add`是交互式身份验证助手。它可以启动提供程序身份验证流程（OAuth/API密钥）或指导您进行手动令牌粘贴，具体取决于您选择的提供程序。

`models auth login`运行提供程序插件的身份验证流程（OAuth/API密钥）。使用`openclaw plugins list`查看安装了哪些提供程序。

示例：

```bash
openclaw models auth login --provider openai-codex --set-default
```

注意：

- `setup-token`和`paste-token`仍然是暴露令牌身份验证方法的提供程序的通用令牌命令。
- `setup-token`需要交互式TTY并运行提供程序的令牌身份验证方法（当它暴露一个时，默认使用该提供程序的`setup-token`方法）。
- `paste-token`接受在其他地方或从自动化生成的令牌字符串。
- `paste-token`需要`--provider`，提示输入令牌值，并将其写入默认配置文件ID`<provider>:manual`，除非您传递`--profile-id`。
- `paste-token --expires-in <duration>`从相对持续时间（如`365d`或`12h`）存储绝对令牌过期时间。
- Anthropic注意：Anthropic员工告诉我们OpenClaw风格的Claude CLI使用再次被允许，因此OpenClaw将Claude CLI重用和`claude -p`使用视为对此集成的认可，除非Anthropic发布新政策。
- Anthropic `setup-token` / `paste-token`仍然作为受支持的OpenClaw令牌路径可用，但OpenClaw现在在可用时优先使用Claude CLI重用和`claude -p`。
