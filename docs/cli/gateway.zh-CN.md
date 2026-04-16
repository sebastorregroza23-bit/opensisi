---
summary: "OpenClaw网关CLI（`openclaw gateway`）— 运行、查询和发现网关"
read_when:
  - 从CLI运行网关（开发或服务器）
  - 调试网关认证、绑定模式和连接性
  - 通过Bonjour发现网关（本地+广域DNS-SD）
title: "gateway"
---

# 网关CLI

网关是OpenClaw的WebSocket服务器（通道、节点、会话、钩子）。

此页面中的子命令位于`openclaw gateway …`之下。

相关文档：

- [/gateway/bonjour](/gateway/bonjour)
- [/gateway/discovery](/gateway/discovery)
- [/gateway/configuration](/gateway/configuration)

## 运行网关

运行本地网关进程：

```bash
openclaw gateway
```

前台别名：

```bash
openclaw gateway run
```

注意：

- 默认情况下，除非在`~/.openclaw/openclaw.json`中设置了`gateway.mode=local`，否则网关拒绝启动。使用`--allow-unconfigured`进行临时/开发运行。
- `openclaw onboard --mode local`和`openclaw setup`应该写入`gateway.mode=local`。如果文件存在但`gateway.mode`缺失，将其视为损坏或被覆盖的配置并修复它，而不是隐式地假设本地模式。
- 如果文件存在但`gateway.mode`缺失，网关将其视为可疑的配置损坏，并拒绝为您“猜测本地”。
- 阻止在没有身份验证的情况下绑定到环回以外的地址（安全护栏）。
- `SIGUSR1`在授权时触发进程内重启（默认启用`commands.restart`；设置`commands.restart: false`以阻止手动重启，同时仍然允许网关工具/配置应用/更新）。
- `SIGINT`/`SIGTERM`处理程序停止网关进程，但它们不恢复任何自定义终端状态。如果您使用TUI或原始模式输入包装CLI，请在退出前恢复终端。

### 选项

- `--port <port>`：WebSocket端口（默认来自配置/环境；通常为`18789`）。
- `--bind <loopback|lan|tailnet|auto|custom>`：监听器绑定模式。
- `--auth <token|password>`：身份验证模式覆盖。
- `--token <token>`：令牌覆盖（也为进程设置`OPENCLAW_GATEWAY_TOKEN`）。
- `--password <password>`：密码覆盖。警告：内联密码可能会在本地进程列表中暴露。
- `--password-file <path>`：从文件读取网关密码。
- `--tailscale <off|serve|funnel>`：通过Tailscale暴露网关。
- `--tailscale-reset-on-exit`：在关闭时重置Tailscale serve/funnel配置。
- `--allow-unconfigured`：允许在配置中没有`gateway.mode=local`的情况下启动网关。这仅为临时/开发引导绕过启动护栏；它不写入或修复配置文件。
- `--dev`：如果缺失则创建开发配置+工作区（跳过BOOTSTRAP.md）。
- `--reset`：重置开发配置+凭据+会话+工作区（需要`--dev`）。
- `--force`：在启动之前杀死选定端口上的任何现有监听器。
- `--verbose`：详细日志。
- `--cli-backend-logs`：仅在控制台中显示CLI后端日志（并启用stdout/stderr）。
- `--ws-log <auto|full|compact>`：websocket日志样式（默认`auto`）。
- `--compact`：`--ws-log compact`的别名。
- `--raw-stream`：将原始模型流事件记录到jsonl。
- `--raw-stream-path <path>`：原始流jsonl路径。

## 查询正在运行的网关

所有查询命令都使用WebSocket RPC。

输出模式：

- 默认：人类可读（在TTY中着色）。
- `--json`：机器可读JSON（无样式/微调器）。
- `--no-color`（或`NO_COLOR=1`）：禁用ANSI，同时保持人类布局。

共享选项（在支持的地方）：

- `--url <url>`：网关WebSocket URL。
- `--token <token>`：网关令牌。
- `--password <password>`：网关密码。
- `--timeout <ms>`：超时/预算（每个命令不同）。
- `--expect-final`：等待“最终”响应（代理调用）。

注意：当您设置`--url`时，CLI不会回退到配置或环境凭据。显式传递`--token`或`--password`。缺少显式凭据是一个错误。

### `gateway health`

```bash
openclaw gateway health --url ws://127.0.0.1:18789
```

### `gateway usage-cost`

从会话日志获取使用成本摘要。

```bash
openclaw gateway usage-cost
openclaw gateway usage-cost --days 7
openclaw gateway usage-cost --json
```

选项：

- `--days <days>`：要包含的天数（默认`30`）。

### `gateway status`

`gateway status`显示网关服务（launchd/systemd/schtasks）加上可选的RPC探测。

```bash
openclaw gateway status
openclaw gateway status --json
openclaw gateway status --require-rpc
```

选项：

- `--url <url>`：添加显式探测目标。仍然探测已配置的远程+本地主机。
- `--token <token>`：探测的令牌身份验证。
- `--password <password>`：探测的密码身份验证。
- `--timeout <ms>`：探测超时（默认`10000`）。
- `--no-probe`：跳过RPC探测（仅服务视图）。
- `--deep`：也扫描系统级服务。
- `--require-rpc`：当RPC探测失败时，以非零退出。不能与`--no-probe`组合。

注意：

- 即使本地CLI配置缺失或无效，`gateway status`仍然可用于诊断。
- 尽可能，`gateway status`为探测身份验证解析已配置的身份验证SecretRefs。
- 如果在此命令路径中未解析必需的身份验证SecretRef，当探测连接/身份验证失败时，`gateway status --json`报告`rpc.authWarning`；显式传递`--token`/`--password`或首先解析秘密源。
- 如果探测成功，则抑制未解析的身份验证引用警告以避免误报。
- 当监听服务不够而您需要网关RPC本身健康时，在脚本和自动化中使用`--require-rpc`。
- `--deep`添加对额外launchd/systemd/schtasks安装的尽力而为扫描。当检测到多个类似网关的服务时，人类输出打印清理提示并警告大多数设置应该每台机器运行一个网关。
- 人类输出包括已解析的文件日志路径加上CLI与服务配置路径/有效性快照，以帮助诊断配置文件或状态目录漂移。
- 在Linux systemd安装上，服务身份验证漂移检查从单元读取`Environment=`和`EnvironmentFile=`值（包括`%h`、带引号的路径、多个文件和可选的`-`文件）。
- 漂移检查使用合并的运行时环境（首先是服务命令环境，然后是进程环境回退）解析`gateway.auth.token` SecretRefs。
- 如果令牌身份验证没有有效激活（显式`gateway.auth.mode`为`password`/`none`/`trusted-proxy`，或者模式未设置，其中密码可以获胜而没有令牌候选可以获胜），则令牌漂移检查跳过配置令牌解析。

### `gateway probe`

`gateway probe`是“调试一切”的命令。它始终探测：

- 您已配置的远程网关（如果设置），以及
- localhost（环回）**即使配置了远程**。

如果您传递`--url`，则该显式目标被添加在两者之前。人类输出将目标标记为：

- `URL (explicit)`
- `Remote (configured)`或`Remote (configured, inactive)`
- `Local loopback`

如果多个网关可达，它会打印所有网关。当您使用隔离的配置文件/端口时（例如，救援机器人），支持多个网关，但大多数安装仍然运行单个网关。

```bash
openclaw gateway probe
openclaw gateway probe --json
```

解释：

- `Reachable: yes`意味着至少一个目标接受了WebSocket连接。
- `RPC: ok`意味着详细的RPC调用（`health`/`status`/`system-presence`/`config.get`）也成功了。
- `RPC: limited - missing scope: operator.read`意味着连接成功，但详细的RPC受范围限制。这被报告为**降级**的可达性，而不是完全失败。
- 只有当没有探测到的目标可达时，退出码才为非零。

JSON注意事项（`--json`）：

- 顶层：
  - `ok`：至少一个目标可达。
  - `degraded`：至少一个目标具有受范围限制的详细RPC。
  - `primaryTargetId`：按此顺序视为活动获胜者的最佳目标：显式URL、SSH隧道、已配置的远程，然后是本地环回。
  - `warnings[]`：带有`code`、`message`和可选`targetIds`的尽力而为警告记录。
  - `network`：从当前配置和主机网络派生的本地环回/tailnet URL提示。
  - `discovery.timeoutMs`和`discovery.count`：用于此探测传递的实际发现预算/结果计数。
- 每个目标（`targets[].connect`）：
  - `ok`：连接+降级分类后的可达性。
  - `rpcOk`：完整详细RPC成功。
  - `scopeLimited`：由于缺少操作员范围，详细RPC失败。

常见警告代码：

- `ssh_tunnel_failed`：SSH隧道设置失败；命令回退到直接探测。
- `multiple_gateways`：多个目标可达；除非您有意运行隔离的配置文件（例如救援机器人），否则这是不寻常的。
- `auth_secretref_unresolved`：无法为失败的目标解析已配置的身份验证SecretRef。
- `probe_scope_limited`：WebSocket连接成功，但详细的RPC受缺少的`operator.read`限制。

#### 通过SSH远程（Mac应用程序奇偶校验）

macOS应用程序的“通过SSH远程”模式使用本地端口转发，以便远程网关（可能仅绑定到环回）在`ws://127.0.0.1:<port>`变得可达。

CLI等效：

```bash
openclaw gateway probe --ssh user@gateway-host
```

选项：

- `--ssh <target>`：`user@host`或`user@host:port`（端口默认为`22`）。
- `--ssh-identity <path>`：身份文件。
- `--ssh-auto`：从已解析的发现端点（`local.`加上已配置的广域域，如果有）中选择第一个发现的网关主机作为SSH目标。忽略仅TXT的提示。

配置（可选，用作默认值）：

- `gateway.remote.sshTarget`
- `gateway.remote.sshIdentity`

### `gateway call <method>`

低级RPC助手。

```bash
openclaw gateway call status
openclaw gateway call logs.tail --params '{"sinceMs": 60000}'
```

选项：

- `--params <json>`：参数的JSON对象字符串（默认`{}`）
- `--url <url>`
- `--token <token>`
- `--password <password>`
- `--timeout <ms>`
- `--expect-final`
- `--json`

注意：

- `--params`必须是有效的JSON。
- `--expect-final`主要用于在最终有效负载之前流式传输中间事件的代理风格RPC。

## 管理网关服务

```bash
openclaw gateway install
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway uninstall
```

命令选项：

- `gateway status`：`--url`、`--token`、`--password`、`--timeout`、`--no-probe`、`--require-rpc`、`--deep`、`--json`
- `gateway install`：`--port`、`--runtime <node|bun>`、`--token`、`--force`、`--json`
- `gateway uninstall|start|stop|restart`：`--json`

注意：

- `gateway install`支持`--port`、`--runtime`、`--token`、`--force`、`--json`。
- 当令牌身份验证需要令牌并且`gateway.auth.token`由SecretRef管理时，`gateway install`验证SecretRef是可解析的，但不将已解析的令牌持久化到服务环境元数据中。
- 如果令牌身份验证需要令牌并且已配置的令牌SecretRef未解析，则安装会安全失败，而不是持久化回退纯文本。
- 对于`gateway run`上的密码身份验证，相对于内联`--password`，首选`OPENCLAW_GATEWAY_PASSWORD`、`--password-file`或SecretRef支持的`gateway.auth.password`。
- 在推断的身份验证模式中，仅shell的`OPENCLAW_GATEWAY_PASSWORD`不会放宽安装令牌要求；在安装托管服务时使用持久配置（`gateway.auth.password`或配置`env`）。
- 如果同时配置了`gateway.auth.token`和`gateway.auth.password`并且`gateway.auth.mode`未设置，则安装会被阻止，直到显式设置模式。
- 生命周期命令接受`--json`用于脚本编写。

## 发现网关（Bonjour）

`gateway discover`扫描网关信标（`_openclaw-gw._tcp`）。

- 多播DNS-SD：`local.`
- 单播DNS-SD（广域Bonjour）：选择一个域（示例：`openclaw.internal.`）并设置拆分DNS + DNS服务器；参见[/gateway/bonjour](/gateway/bonjour)

只有启用了Bonjour发现的网关（默认）才会广告信标。

广域发现记录包括（TXT）：

- `role`（网关角色提示）
- `transport`（传输提示，例如`gateway`）
- `gatewayPort`（WebSocket端口，通常为`18789`）
- `sshPort`（可选；当它缺失时，客户端将SSH目标默认设置为`22`）
- `tailnetDns`（MagicDNS主机名，当可用时）
- `gatewayTls`/`gatewayTlsSha256`（TLS启用+证书指纹）
- `cliPath`（写入广域区域的远程安装提示）

### `gateway discover`

```bash
openclaw gateway discover
```

选项：

- `--timeout <ms>`：每个命令超时（浏览/解析）；默认`2000`。
- `--json`：机器可读输出（也禁用样式/微调器）。

示例：

```bash
openclaw gateway discover --timeout 4000
openclaw gateway discover --json | jq '.beacons[].wsUrl'
```

注意：

- 当启用广域域时，CLI扫描`local.`加上已配置的广域域。
- JSON输出中的`wsUrl`是从已解析的服务端点派生的，而不是从仅TXT的提示（如`lanHost`或`tailnetDns`）派生的。
- 在`local.` mDNS上，仅当`discovery.mdns.mode`为`full`时，才会广播`sshPort`和`cliPath`。广域DNS-SD仍然写入`cliPath`；`sshPort`在那里也保持可选。
