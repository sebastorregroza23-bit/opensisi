---
summary: "OpenClaw 引导设置选项和流程概述"
read_when:
  - 选择引导设置路径
  - 设置新环境
title: "引导设置概述"
sidebarTitle: "引导设置概述"
---

# 引导设置概述

OpenClaw 有两种引导设置路径。两者都配置认证、网关和可选的聊天频道 —— 它们只是在与设置交互的方式上有所不同。

## 我应该使用哪种路径？

|                | CLI 引导设置                         | macOS 应用引导设置      |
| -------------- | ----------------------------------- | ---------------------- |
| **平台**       | macOS、Linux、Windows（原生或 WSL2） | 仅限 macOS             |
| **界面**       | 终端向导                            | 应用中的引导式 UI       |
| **最适合**     | 服务器、无头设备、完全控制          | 桌面 Mac、可视化设置    |
| **自动化**     | `--non-interactive` 用于脚本        | 仅限手动               |
| **命令**       | `openclaw onboard`                  | 启动应用               |

大多数用户应该从 **CLI 引导设置** 开始 —— 它在任何地方都能工作，并且给你最大的控制权。

## 引导设置配置内容

无论你选择哪种路径，引导设置都会配置：

1. **模型提供商和认证** — 你选择的提供商的 API 密钥、OAuth 或设置令牌
2. **工作区** — 代理文件、引导模板和内存的目录
3. **网关** — 端口、绑定地址、认证模式
4. **频道**（可选）— 内置和捆绑的聊天频道，如 BlueBubbles、Discord、Feishu、Google Chat、Mattermost、Microsoft Teams、Telegram、WhatsApp 等
5. **守护进程**（可选）— 后台服务，使网关自动启动

## CLI 引导设置

在任何终端中运行：

```bash
openclaw onboard
```

添加 `--install-daemon` 以在一步中同时安装后台服务。

完整参考：[引导设置（CLI）](/start/wizard)
CLI 命令文档：[`openclaw onboard`](/cli/onboard)

## macOS 应用引导设置

打开 OpenClaw 应用。首次运行向导会通过视觉界面引导你完成相同的步骤。

完整参考：[引导设置（macOS 应用）](/start/onboarding)

## 自定义或未列出的提供商

如果你的提供商未在引导设置中列出，请选择 **自定义提供商** 并输入：

- API 兼容模式（OpenAI 兼容、Anthropic 兼容或自动检测）
- 基础 URL 和 API 密钥
- 模型 ID 和可选别名

多个自定义端点可以共存 —— 每个都有自己的端点 ID。