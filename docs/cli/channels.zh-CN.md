---
summary: "`openclaw channels` 的CLI参考（帐户、状态、登录/注销、日志）"
read_when:
  - 你想添加/删除通道帐户（WhatsApp/Telegram/Discord/Google Chat/Slack/Mattermost（插件）/Signal/iMessage/Matrix）
  - 你想检查通道状态或跟踪通道日志
title: "channels"
---

# `openclaw channels`

在网关上管理聊天通道帐户及其运行时状态。

相关文档：

- 通道指南：[Channels](/channels/index)
- 网关配置：[Configuration](/gateway/configuration)

## 常用命令

```bash
openclaw channels list
openclaw channels status
openclaw channels capabilities
openclaw channels capabilities --channel discord --target channel:123
openclaw channels resolve --channel slack "#general" "@jane"
openclaw channels logs --channel all
```

## 状态/功能/解析/日志

- `channels status`：`--probe`、`--timeout <ms>`、`--json`
- `channels capabilities`：`--channel <name>`、`--account <id>`（仅与`--channel`一起使用）、`--target <dest>`、`--timeout <ms>`、`--json`
- `channels resolve`：`<entries...>`、`--channel <name>`、`--account <id>`、`--kind <auto|user|group>`、`--json`
- `channels logs`：`--channel <name|all>`、`--lines <n>`、`--json`

`channels status --probe`是实时路径：在可达的网关上，它运行每个帐户的`probeAccount`和可选的`auditAccount`检查，因此输出可以包括传输状态加上探测结果，例如`works`、`probe failed`、`audit ok`或`audit failed`。如果网关不可达，`channels status`回退到仅配置摘要而不是实时探测输出。

## 添加/删除帐户

```bash
openclaw channels add --channel telegram --token <bot-token>
openclaw channels add --channel nostr --private-key "$NOSTR_PRIVATE_KEY"
openclaw channels remove --channel telegram --delete
```

提示：`openclaw channels add --help`显示每个通道的标志（令牌、私钥、应用令牌、signal-cli路径等）。

常见的非交互式添加表面包括：

- 机器人令牌通道：`--token`、`--bot-token`、`--app-token`、`--token-file`
- Signal/iMessage传输字段：`--signal-number`、`--cli-path`、`--http-url`、`--http-host`、`--http-port`、`--db-path`、`--service`、`--region`
- Google Chat字段：`--webhook-path`、`--webhook-url`、`--audience-type`、`--audience`
- Matrix字段：`--homeserver`、`--user-id`、`--access-token`、`--password`、`--device-name`、`--initial-sync-limit`
- Nostr字段：`--private-key`、`--relay-urls`
- Tlon字段：`--ship`、`--url`、`--code`、`--group-channels`、`--dm-allowlist`、`--auto-discover-channels`
- `--use-env`用于支持的默认帐户环境支持的身份验证

当你不带标志运行`openclaw channels add`时，交互式向导可以提示：

- 每个选定通道的帐户ID
- 这些帐户的可选显示名称
- `Bind configured channel accounts to agents now?`

如果你确认立即绑定，向导会询问哪个代理应该拥有每个已配置的通道帐户并写入帐户范围的路由绑定。

你也可以稍后使用`openclaw agents bindings`、`openclaw agents bind`和`openclaw agents unbind`管理相同的路由规则（参见[agents](/cli/agents)）。

当你向仍在使用单帐户顶层设置的通道添加非默认帐户时，OpenClaw会在写入新帐户之前将帐户范围的顶层值提升到通道的帐户映射中。大多数通道将这些值放在`channels.<channel>.accounts.default`中，但捆绑通道可以保留现有的匹配提升帐户。Matrix是当前示例：如果一个命名帐户已存在，或者`defaultAccount`指向现有的命名帐户，提升会保留该帐户而不是创建新的`accounts.default`。

路由行为保持一致：

- 现有的仅通道绑定（无`accountId`）继续匹配默认帐户。
- `channels add`在非交互模式下不会自动创建或重写绑定。
- 交互式设置可以可选地添加帐户范围的绑定。

如果你的配置已经处于混合状态（存在命名帐户并且仍然设置了顶层单帐户值），请运行`openclaw doctor --fix`将帐户范围的值移动到为该通道选择的提升帐户中。大多数通道提升到`accounts.default`；Matrix可以保留现有的命名/默认目标。

## 登录/注销（交互式）

```bash
openclaw channels login --channel whatsapp
openclaw channels logout --channel whatsapp
```

注意：

- `channels login`支持`--verbose`。
- 当仅配置了一个支持的登录目标时，`channels login`/`logout`可以推断通道。

## 故障排除

- 运行`openclaw status --deep`进行广泛探测。
- 使用`openclaw doctor`进行引导修复。
- `openclaw channels list`打印`Claude: HTTP 403 ... user:profile` → 使用快照需要`user:profile`范围。使用`--no-usage`，或提供claude.ai会话密钥（`CLAUDE_WEB_SESSION_KEY`/`CLAUDE_WEB_COOKIE`），或通过Claude CLI重新认证。
- 当网关不可达时，`openclaw channels status`回退到仅配置摘要。如果通过SecretRef配置了支持的通道凭据但在当前命令路径中不可用，它会将该帐户报告为已配置并带有降级说明，而不是显示为未配置。

## 功能探测

获取提供程序功能提示（可用时的意图/范围）加上静态功能支持：

```bash
openclaw channels capabilities
openclaw channels capabilities --channel discord --target channel:123
```

注意：

- `--channel`是可选的；省略它以列出每个通道（包括扩展）。
- `--account`仅在与`--channel`一起使用时有效。
- `--target`接受`channel:<id>`或原始数字通道ID，并且仅适用于Discord。
- 探测是提供程序特定的：Discord意图+可选通道权限；Slack机器人+用户范围；Telegram机器人标志+webhook；Signal守护程序版本；Microsoft Teams应用令牌+Graph角色/范围（在已知处注释）。没有探测的通道报告`Probe: unavailable`。

## 将名称解析为ID

使用提供程序目录将通道/用户名解析为ID：

```bash
openclaw channels resolve --channel slack "#general" "@jane"
openclaw channels resolve --channel discord "My Server/#support" "@someone"
openclaw channels resolve --channel matrix "Project Room"
```

注意：

- 使用`--kind user|group|auto`强制目标类型。
- 当多个条目共享相同名称时，解析优先考虑活动匹配。
- `channels resolve`是只读的。如果选定的帐户通过SecretRef配置但该凭据在当前命令路径中不可用，则该命令返回带有说明的降级未解析结果，而不是中止整个运行。
