---
summary: "`openclaw cron` 的CLI参考（调度和运行后台作业）"
read_when:
  - 你想要调度作业和唤醒
  - 你在调试cron执行和日志
title: "cron"
---

# `openclaw cron`

为网关调度程序管理cron作业。

相关内容：

- Cron作业：[Cron jobs](/automation/cron-jobs)

提示：运行`openclaw cron --help`获取完整的命令表面。

注意：隔离的`cron add`作业默认为`--announce`传递。使用`--no-deliver`保持输出内部。`--deliver`仍然作为`--announce`的弃用别名保留。

注意：cron拥有的隔离运行期望纯文本摘要，并且运行者拥有最终发送路径。`--no-deliver`保持运行内部；它不将传递交还给代理的消息工具。

注意：一次性（`--at`）作业在成功后默认删除。使用`--keep-after-run`保留它们。

注意：`--session`支持`main`、`isolated`、`current`和`session:<id>`。
使用`current`在创建时绑定到活动会话，或使用`session:<id>`作为显式持久会话键。

注意：对于一次性CLI作业，无偏移的`--at`日期时间被视为UTC，除非你还传递`--tz <iana>`，它会在给定的时区中解释该本地挂钟时间。

注意：重复作业现在在连续错误后使用指数重试退避（30s → 1m → 5m → 15m → 60m），然后在下次成功运行后返回正常调度。

注意：`openclaw cron run`现在在手动运行排队执行后立即返回。成功的响应包括`{ ok: true, enqueued: true, runId }`；使用`openclaw cron runs --id <job-id>`跟踪最终结果。

注意：`openclaw cron run <job-id>`默认强制运行。使用`--due`保持较旧的“仅在到期时运行”行为。

注意：隔离的cron回合抑制过时的仅确认回复。如果第一个结果只是临时状态更新，并且没有后代子代理运行负责最终答案，cron会在传递前重新提示一次以获取真实结果。

注意：如果隔离的cron运行仅返回静默令牌（`NO_REPLY` / `no_reply`），cron会抑制直接出站传递以及回退排队摘要路径，因此不会向聊天发布任何内容。

注意：`cron add|edit --model ...`为作业使用该选定的允许模型。如果模型不允许，cron会警告并回退到作业的代理/默认模型选择。配置的回退链仍然适用，但没有显式每作业回退列表的纯模型覆盖不再附加代理主作为隐藏的额外重试目标。

注意：隔离的cron模型优先级首先是Gmail钩子覆盖，然后是每作业`--model`，然后是任何存储的cron会话模型覆盖，然后是正常的代理/默认选择。

注意：隔离的cron快速模式遵循已解析的实时模型选择。模型配置`params.fastMode`默认应用，但存储的会话`fastMode`覆盖仍然优先于配置。

注意：如果隔离运行抛出`LiveSessionModelSwitchError`，cron会在重试之前持久化切换的提供程序/模型（以及存在时的切换的身份验证配置文件覆盖）。外部重试循环在初始尝试后限制为2次切换重试，然后中止而不是永远循环。

注意：失败通知首先使用`delivery.failureDestination`，然后是全局`cron.failureDestination`，最后在没有配置显式失败目标时回退到作业的主要公告目标。

注意：保留/修剪在配置中控制：

- `cron.sessionRetention`（默认`24h`）修剪已完成的隔离运行会话。
- `cron.runLog.maxBytes` + `cron.runLog.keepLines`修剪`~/.openclaw/cron/runs/<jobId>.jsonl`。

升级注意：如果你有来自当前传递/存储格式之前的较旧cron作业，请运行`openclaw doctor --fix`。Doctor现在标准化旧版cron字段（`jobId`、`schedule.cron`、包括旧版`threadId`的顶层传递字段、有效负载`provider`传递别名），并在配置`cron.webhook`时将简单的`notify: true` webhook回退作业迁移到显式webhook传递。

## 常见编辑

更新传递设置而不更改消息：

```bash
openclaw cron edit <job-id> --announce --channel telegram --to "123456789"
```

禁用隔离作业的传递：

```bash
openclaw cron edit <job-id> --no-deliver
```

为隔离作业启用轻量级引导上下文：

```bash
openclaw cron edit <job-id> --light-context
```

公告到特定通道：

```bash
openclaw cron edit <job-id> --announce --channel slack --to "channel:C1234567890"
```

创建具有轻量级引导上下文的隔离作业：

```bash
openclaw cron add \
  --name "Lightweight morning brief" \
  --cron "0 7 * * *" \
  --session isolated \
  --message "Summarize overnight updates." \
  --light-context \
  --no-deliver
```

`--light-context`仅适用于隔离的代理回合作业。对于cron运行，轻量级模式保持引导上下文为空，而不是注入完整的工作区引导集。

传递所有权注意：

- Cron拥有的隔离作业始终通过cron运行者（`announce`、`webhook`或仅内部的`none`）路由最终用户可见的传递。
- 如果任务提到向某些外部收件人发送消息，代理应该在其结果中描述预期的目的地，而不是尝试直接发送它。

## 常见管理命令

手动运行：

```bash
openclaw cron run <job-id>
openclaw cron run <job-id> --due
openclaw cron runs --id <job-id> --limit 50
```

代理/会话重新定位：

```bash
openclaw cron edit <job-id> --agent ops
openclaw cron edit <job-id> --clear-agent
openclaw cron edit <job-id> --session current
openclaw cron edit <job-id> --session "session:daily-brief"
```

传递调整：

```bash
openclaw cron edit <job-id> --announce --channel slack --to "channel:C1234567890"
openclaw cron edit <job-id> --best-effort-deliver
openclaw cron edit <job-id> --no-best-effort-deliver
openclaw cron edit <job-id> --no-deliver
```

失败传递注意：

- `delivery.failureDestination`支持隔离作业。
- 主会话作业仅在主要传递模式为`webhook`时可以使用`delivery.failureDestination`。
- 如果你没有设置任何失败目标并且作业已经向通道公告，失败通知会重用相同的公告目标。
