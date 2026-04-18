---
summary: "`openclaw setup` 的CLI参考（初始化配置+工作区）"
read_when:
  - 你正在进行首次运行设置而不使用完整的CLI引导
  - 你想设置默认工作区路径
title: "setup"
---

# `openclaw setup`

初始化`~/.openclaw/openclaw.json`和代理工作区。

相关内容：

- 快速开始：[Getting started](/start/getting-started)
- CLI引导：[Onboarding (CLI)](/start/wizard)

## 示例

```bash
openclaw setup
openclaw setup --workspace ~/.openclaw/workspace
openclaw setup --wizard
openclaw setup --non-interactive --mode remote --remote-url wss://gateway-host:18789 --remote-token <token>
```

## 选项

- `--workspace <dir>`：代理工作区目录（存储为`agents.defaults.workspace`）
- `--wizard`：运行引导
- `--non-interactive`：运行引导而不提示
- `--mode <local|remote>`：引导模式
- `--remote-url <url>`：远程网关WebSocket URL
- `--remote-token <token>`：远程网关令牌

要通过setup运行引导：

```bash
openclaw setup --wizard
```

注意：

- 普通的`openclaw setup`初始化配置+工作区而不使用完整的引导流程。
- 当存在任何引导标志时（`--wizard`、`--non-interactive`、`--mode`、`--remote-url`、`--remote-token`），引导会自动运行。
