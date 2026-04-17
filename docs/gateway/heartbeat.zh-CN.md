---
summary: "心跳轮询消息和通知规则"
read_when:
  - 调整心跳节奏或消息传递
  - 在定时任务和心跳之间做决策
title: "心跳"
---

# 心跳（网关）

> **心跳还是定时任务？** 有关何时使用每种的指导，请参见[自动化和任务](/automation)。

心跳在主会话中运行**周期性代理回合**，这样模型可以在不向你发送垃圾邮件的情况下呈现任何需要关注的内容。

心跳是一个计划的主会话回合——它**不会**创建[后台任务](/automation/tasks)记录。
任务记录用于分离的工作（ACP运行、子代理、隔离的定时任务）。

故障排除：[定时任务](/automation/cron-jobs#troubleshooting)

## 快速开始（初学者）

1. 保持心跳启用（默认是`30m`，或者对于Anthropic OAuth/令牌认证是`1h`，包括Claude CLI重用）或设置你自己的节奏。
2. 在代理工作区中创建一个小的`HEARTBEAT.md`检查表或`tasks:`块（可选但推荐）。
3. 决定心跳消息应该去哪里（`target: "none"`是默认值；设置`target: "last"`以路由到最后一个联系人）。
4. 可选：启用心跳推理交付以增加透明度。
5. 可选：如果心跳运行只需要`HEARTBEAT.md`，使用轻量级引导上下文。
6. 可选：启用隔离会话以避免每次心跳发送完整对话历史。
7. 可选：将心跳限制在活动时间（本地时间）。

示例配置：

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last", // 显式交付到最后一个联系人（默认是"none"）
        directPolicy: "allow", // 默认：允许直接/DM目标；设置"block"以抑制
        lightContext: true, // 可选：仅从引导文件注入HEARTBEAT.md
        isolatedSession: true, // 可选：每次运行使用新会话（无对话历史）
        // activeHours: { start: "08:00", end: "24:00" },
        // includeReasoning: true, // 可选：也发送单独的`Reasoning:`消息
      },
    },
  },
}
```

## 默认值

- 间隔：`30m`（或者当Anthropic OAuth/令牌认证是检测到的认证模式时是`1h`，包括Claude CLI重用）。设置`agents.defaults.heartbeat.every`或每个代理的`agents.list[].heartbeat.every`；使用`0m`以禁用。
- 提示正文（可通过`agents.defaults.heartbeat.prompt`配置）：
  `Read HEARTBEAT.md if it exists (workspace context). Follow it strictly. Do not infer or repeat old tasks from prior chats. If nothing needs attention, reply HEARTBEAT_OK.`
- 心跳提示**逐字**作为用户消息发送。系统
  提示仅在默认代理启用心跳且运行在内部标记时才包括“心跳”部分。
- 当使用`0m`禁用心跳时，正常运行也会从引导上下文中省略`HEARTBEAT.md`，因此模型看不到仅心跳指令。
- 活动时间（`heartbeat.activeHours`）在配置的时区中检查。
  在窗口之外，心跳会被跳过，直到窗口内的下一个滴答。

## 心跳提示的用途

默认提示故意很宽泛：

- **后台任务**：“考虑未完成的任务”促使代理审查
  后续工作（收件箱、日历、提醒、排队工作）并呈现任何紧急事项。
- **人类签到**：“白天偶尔检查一下你的人类”促使偶尔的轻量级“你需要什么？”消息，但通过使用你配置的本地时区（参见[/concepts/timezone](/concepts/timezone)）避免夜间垃圾邮件。

心跳可以对已完成的[后台任务](/automation/tasks)做出反应，但心跳运行本身不会创建任务记录。

如果你希望心跳做一些非常具体的事情（例如“检查Gmail PubSub统计”或“验证网关健康”），将`agents.defaults.heartbeat.prompt`（或`agents.list[].heartbeat.prompt`）设置为自定义正文（逐字发送）。

## 响应契约

- 如果没有需要关注的内容，回复**`HEARTBEAT_OK`**。
- 在心跳运行期间，当`HEARTBEAT_OK`出现在回复的**开头或结尾**时，OpenClaw将其视为确认。如果剩余内容**≤ `ackMaxChars`**（默认值：300），则该令牌被剥离且回复被丢弃。
- 如果`HEARTBEAT_OK`出现在回复的**中间**，则不会特别对待它。
- 对于警报，**不要**包含`HEARTBEAT_OK`；仅返回警报文本。

在心跳之外，消息开头/结尾的杂散`HEARTBEAT_OK`会被剥离并记录；仅为`HEARTBEAT_OK`的消息会被丢弃。

## 配置

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m", // 默认：30m（0m禁用）
        model: "anthropic/claude-opus-4-6",
        includeReasoning: false, // 默认：false（可用时交付单独的Reasoning:消息）
        lightContext: false, // 默认：false；true仅从工作区引导文件保留HEARTBEAT.md
        isolatedSession: false, // 默认：false；true在新会话中运行每个心跳（无对话历史）
        target: "last", // 默认：none | 选项：last | none | <channel id>（核心或插件，例如"bluebubbles"）
        to: "+15551234567", // 可选的特定于频道的覆盖
        accountId: "ops-bot", // 可选的多账户频道id
        prompt: "Read HEARTBEAT.md if it exists (workspace context). Follow it strictly. Do not infer or repeat old tasks from prior chats. If nothing needs attention, reply HEARTBEAT_OK.",
        ackMaxChars: 300, // HEARTBEAT_OK之后允许的最大字符数
      },
    },
  },
}
```

### 范围和优先级

- `agents.defaults.heartbeat`设置全局心跳行为。
- `agents.list[].heartbeat`合并在上面；如果任何代理有`heartbeat`块，**只有那些代理**运行心跳。
- `channels.defaults.heartbeat`设置所有频道的可见性默认值。
- `channels.<channel>.heartbeat`覆盖频道默认值。
- `channels.<channel>.accounts.<id>.heartbeat`（多账户频道）覆盖每频道设置。

### 每个代理的心跳

如果任何`agents.list[]`条目包含`heartbeat`块，**只有那些代理**
运行心跳。每个代理块合并在`agents.defaults.heartbeat`之上
（因此你可以设置一次共享默认值并按代理覆盖）。

示例：两个代理，只有第二个代理运行心跳。

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last", // 显式交付到最后一个联系人（默认是"none"）
      },
    },
    list: [
      { id: "main", default: true },
      {
        id: "ops",
        heartbeat: {
          every: "1h",
          target: "whatsapp",
          to: "+15551234567",
          timeoutSeconds: 45,
          prompt: "Read HEARTBEAT.md if it exists (workspace context). Follow it strictly. Do not infer or repeat old tasks from prior chats. If nothing needs attention, reply HEARTBEAT_OK.",
        },
      },
    ],
  },
}
```

### 活动时间示例

将心跳限制在特定时区的工作时间内：

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "last", // 显式交付到最后一个联系人（默认是"none"）
        activeHours: {
          start: "09:00",
          end: "22:00",
          timezone: "America/New_York", // 可选；如果设置了userTimezone则使用，否则使用主机时区
        },
      },
    },
  },
}
```

在此窗口之外（东部时间上午9点之前或晚上10点之后），心跳会被跳过。窗口内的下一个计划滴答将正常运行。

### 24/7设置

如果你希望心跳全天运行，请使用以下模式之一：

- 完全省略`activeHours`（无时间窗口限制；这是默认行为）。
- 设置全天窗口：`activeHours: { start: "00:00", end: "24:00" }`。

不要设置相同的`start`和`end`时间（例如`08:00`到`08:00`）。
这被视为零宽度窗口，因此心跳总是被跳过。

### 多账户示例

使用`accountId`在像Telegram这样的多账户频道上定位特定账户：

```json5
{
  agents: {
    list: [
      {
        id: "ops",
        heartbeat: {
          every: "1h",
          target: "telegram",
          to: "12345678:topic:42", // 可选：路由到特定主题/线程
          accountId: "ops-bot",
        },
      },
    ],
  },
  channels: {
    telegram: {
      accounts: {
        "ops-bot": { botToken: "YOUR_TELEGRAM_BOT_TOKEN" },
      },
    },
  },
}
```

### 字段说明

- `every`：心跳间隔（持续时间字符串；默认单位=分钟）。
- `model`：心跳运行的可选模型覆盖（`provider/model`）。
- `includeReasoning`：启用时，可用时还交付单独的`Reasoning:`消息（与`/reasoning on`形状相同）。
- `lightContext`：true时，心跳运行使用轻量级引导上下文，并仅从工作区引导文件保留`HEARTBEAT.md`。
- `isolatedSession`：true时，每个心跳在没有先前对话历史的新会话中运行。使用与cron `sessionTarget: "isolated"`相同的隔离模式。大幅减少每个心跳的令牌成本。与`lightContext: true`结合使用以获得最大节省。交付路由仍然使用主会话上下文。
- `session`：心跳运行的可选会话密钥。
  - `main`（默认）：代理主会话。
  - 显式会话密钥（从`openclaw sessions --json`或[会话CLI](/cli/sessions)复制）。
  - 会话密钥格式：参见[会话](/concepts/session)和[群组](/channels/groups)。
- `target`：
  - `last`：交付到最后使用的外部频道。
  - 显式频道：任何配置的频道或插件id，例如`discord`、`matrix`、`telegram`或`whatsapp`。
  - `none`（默认）：运行心跳但**不**外部交付。
- `directPolicy`：控制直接/DM交付行为：
  - `allow`（默认）：允许直接/DM心跳交付。
  - `block`：抑制直接/DM交付（`reason=dm-blocked`）。
- `to`：可选的收件人覆盖（特定于频道的id，例如WhatsApp的E.164或Telegram聊天id）。对于Telegram主题/线程，使用`<chatId>:topic:<messageThreadId>`。
- `accountId`：多账户频道的可选账户id。当`target: "last"`时，账户id适用于解析的最后一个频道，如果它支持账户；否则被忽略。如果账户id与解析频道的配置账户不匹配，则跳过交付。
- `prompt`：覆盖默认提示正文（不合并）。
- `ackMaxChars`：交付前`HEARTBEAT_OK`之后允许的最大字符数。
- `suppressToolErrorWarnings`：true时，在心跳运行期间抑制工具错误警告有效载荷。
- `activeHours`：将心跳运行限制在时间窗口内。具有`start`（HH:MM，包括；使用`00:00`表示一天开始）、`end`（HH:MM不包括；`24:00`允许用于一天结束）和可选`timezone`的对象。
  - 省略或`"user"`：如果设置了`agents.defaults.userTimezone`则使用，否则回退到主机系统时区。
  - `"local"`：始终使用主机系统时区。
  - 任何IANA标识符（例如`America/New_York`）：直接使用；如果无效，则回退到上面的`"user"`行为。
  - 对于活动窗口，`start`和`end`不得相等；相等的值被视为零宽度（始终在窗口之外）。
  - 在活动窗口之外，心跳会被跳过，直到窗口内的下一个滴答。

## 交付行为

- 心跳默认在代理的主会话中运行（`agent:<id>:<mainKey>`），
  或者当`session.scope = "global"`时为`global`。设置`session`以覆盖到特定
  频道会话（Discord/WhatsApp/etc.）。
- `session`仅影响运行上下文；交付由`target`和`to`控制。
- 要交付到特定频道/收件人，设置`target` + `to`。使用
  `target: "last"`，交付使用该会话的最后一个外部频道。
- 默认情况下，心跳交付允许直接/DM目标。设置`directPolicy: "block"`以在仍运行心跳回合时抑制直接目标发送。
- 如果主队列繁忙，心跳会被跳过并在以后重试。
- 如果`target`解析为没有外部目的地，运行仍然会发生，但不会发送
  出站消息。
- 如果`showOk`、`showAlerts`和`useIndicator`都被禁用，运行会被提前跳过为`reason=alerts-disabled`。
- 如果仅警报交付被禁用，OpenClaw仍然可以运行心跳、更新到期任务时间戳、恢复会话空闲时间戳并抑制向外警报有效载荷。
- 仅心跳的回复**不会**保持会话活动；最后的`updatedAt`
  被恢复，因此空闲过期行为正常。
- 分离的[后台任务](/automation/tasks)可以在主会话应该快速注意到某些事情时入队系统事件并唤醒心跳。该唤醒不会使心跳运行后台任务。

## 可见性控制

默认情况下，`HEARTBEAT_OK`确认被抑制，而警报内容被
交付。你可以按频道或按账户调整此设置：

```yaml
channels:
  defaults:
    heartbeat:
      showOk: false # 隐藏HEARTBEAT_OK（默认）
      showAlerts: true # 显示警报消息（默认）
      useIndicator: true # 发出指示器事件（默认）
  telegram:
    heartbeat:
      showOk: true # 在Telegram上显示OK确认
  whatsapp:
    accounts:
      work:
        heartbeat:
          showAlerts: false # 抑制此账户的警报交付
```

优先级：每账户 → 每频道 → 频道默认值 → 内置默认值。

### 每个标志的作用

- `showOk`：当模型返回仅OK的回复时，发送`HEARTBEAT_OK`确认。
- `showAlerts`：当模型返回非OK的回复时，发送警报内容。
- `useIndicator`：为UI状态表面发出指示器事件。

如果**所有三个**都是false，OpenClaw完全跳过心跳运行（不调用模型）。

### 每频道与每账户示例

```yaml
channels:
  defaults:
    heartbeat:
      showOk: false
      showAlerts: true
      useIndicator: true
  slack:
    heartbeat:
      showOk: true # 所有Slack账户
    accounts:
      ops:
        heartbeat:
          showAlerts: false # 仅抑制ops账户的警报
  telegram:
    heartbeat:
      showOk: true
```

### 常见模式

| 目标                         | 配置                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| 默认行为（静默OK，警报开启） | _(无需配置)_                                                                             |
| 完全静默（无消息，无指示器） | `channels.defaults.heartbeat: { showOk: false, showAlerts: false, useIndicator: false }` |
| 仅指示器（无消息）           | `channels.defaults.heartbeat: { showOk: false, showAlerts: false, useIndicator: true }`  |
| 仅一个频道的OK               | `channels.telegram.heartbeat: { showOk: true }`                                          |

## HEARTBEAT.md（可选）

如果`HEARTBEAT.md`文件存在于工作区中，默认提示告诉代理
读取它。把它想象成你的“心跳检查表”：小、稳定且
每30分钟包含一次是安全的。

在正常运行中，`HEARTBEAT.md`仅在默认代理启用心跳指导时才会注入。使用`0m`禁用心跳节奏或
设置`includeSystemPromptSection: false`会将其从正常引导上下文中省略。

如果`HEARTBEAT.md`存在但实际上是空的（只有空行和markdown
标题如`# Heading`），OpenClaw会跳过心跳运行以节省API调用。
该跳过被报告为`reason=empty-heartbeat-file`。
如果文件缺失，心跳仍然运行，模型决定做什么。

保持它很小（短检查表或提醒）以避免提示膨胀。

示例`HEARTBEAT.md`：

```md
# 心跳检查表

- 快速扫描：收件箱中有什么紧急的吗？
- 如果是白天，并且没有其他待处理事项，请进行轻量级签到。
- 如果任务被阻止，写下*缺少什么*，下次问Peter。
```

### `tasks:`块

`HEARTBEAT.md`还支持一个小型结构化`tasks:`块，用于心跳内部基于间隔的检查。

示例：

```md
tasks:

- name: inbox-triage
  interval: 30m
  prompt: "Check for urgent unread emails and flag anything time sensitive."
- name: calendar-scan
  interval: 2h
  prompt: "Check for upcoming meetings that need prep or follow-up."

# 附加说明

- 保持警报简短。
- 如果在所有到期任务之后没有需要关注的内容，回复HEARTBEAT_OK。
```

行为：

- OpenClaw解析`tasks:`块并根据每个任务自己的`interval`检查。
- 仅**到期**的任务包含在该滴答的心跳提示中。
- 如果没有任务到期，心跳被完全跳过（`reason=no-tasks-due`）以避免浪费的模型调用。
- `HEARTBEAT.md`中的非任务内容被保留，并在到期任务列表之后附加为额外上下文。
- 任务最后运行时间戳存储在会话状态（`heartbeatTaskState`）中，因此间隔在正常重启后仍然存在。
- 任务时间戳仅在心跳运行完成其正常回复路径后才前进。跳过的`empty-heartbeat-file` / `no-tasks-due`运行不会将任务标记为已完成。

当你希望一个心跳文件在不为每次滴答支付所有费用的情况下保存多个定期检查时，任务模式很有用。

### 代理可以更新HEARTBEAT.md吗？

是的——如果你要求它这样做。

`HEARTBEAT.md`只是代理工作区中的一个普通文件，因此你可以告诉代理（在正常聊天中）类似：

- “更新`HEARTBEAT.md`以添加每日日历检查。”
- “重写`HEARTBEAT.md`，使其更短并专注于收件箱后续工作。”

如果你希望这主动发生，你还可以在
你的心跳提示中包含一个显式行，例如：“如果检查表变得过时，用更好的一个更新HEARTBEAT.md。”

安全说明：不要将秘密（API密钥、电话号码、私人令牌）放入
`HEARTBEAT.md`——它成为提示上下文的一部分。

## 手动唤醒（按需）

你可以入队系统事件并使用以下命令触发立即心跳：

```bash
openclaw system event --text "Check for urgent follow-ups" --mode now
```

如果多个代理配置了`heartbeat`，手动唤醒会立即运行每个这些代理心跳。

使用`--mode next-heartbeat`等待下一个计划滴答。

## 推理交付（可选）

默认情况下，心跳仅交付最终的“答案”有效载荷。

如果你希望透明度，启用：

- `agents.defaults.heartbeat.includeReasoning: true`

启用时，心跳还将交付一个单独的消息，前缀为
`Reasoning:`（与`/reasoning on`形状相同）。当代理管理多个会话/代码库并且你想看看为什么它决定ping你时，这可能很有用——但它也可能泄露比你想要的更多内部细节。在群聊中最好保持关闭。

## 成本意识

心跳运行完整的代理回合。更短的间隔消耗更多令牌。为了降低成本：

- 使用`isolatedSession: true`以避免发送完整对话历史（每次运行从~100K令牌降低到~2-5K）。
- 使用`lightContext: true`以将引导文件限制为仅`HEARTBEAT.md`。
- 设置更便宜的`model`（例如`ollama/llama3.2:1b`）。
- 保持`HEARTBEAT.md`小。
- 如果你只想要内部状态更新，使用`target: "none"`。

## 相关

- [自动化和任务](/automation) — 所有自动化机制一览
- [后台任务](/automation/tasks) — 分离的工作如何被跟踪
- [时区](/concepts/timezone) — 时区如何影响心跳调度
- [故障排除](/automation/cron-jobs#troubleshooting) — 调试自动化问题
