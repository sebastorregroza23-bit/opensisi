---
summary: "代理引导仪式，用于初始化工作区和身份文件"
read_when:
  - 了解代理首次运行时发生的情况
  - 了解引导文件的位置
  - 调试引导身份设置
title: "代理引导"
sidebarTitle: "引导"
---

# 代理引导

引导是**首次运行**的仪式，用于准备代理工作区并收集身份详细信息。它发生在引导设置之后，当代理首次启动时。

## 引导的作用

在代理首次运行时，OpenClaw 会引导工作区（默认 `~/.openclaw/workspace`）：

- 生成 `AGENTS.md`、`BOOTSTRAP.md`、`IDENTITY.md`、`USER.md`。
- 运行简短的问答仪式（一次一个问题）。
- 将身份和偏好设置写入 `IDENTITY.md`、`USER.md`、`SOUL.md`。
- 完成后删除 `BOOTSTRAP.md`，使其仅运行一次。

## 运行位置

引导始终在**网关主机**上运行。如果 macOS 应用连接到远程网关，工作区和引导文件将存在于该远程机器上。

<Note>
当网关在另一台机器上运行时，请在网关主机上编辑工作区文件（例如，`user@gateway-host:~/.openclaw/workspace`）。
</Note>

## 相关文档

- macOS 应用引导设置：[引导设置](/start/onboarding)
- 工作区布局：[代理工作区](/concepts/agent-workspace)
