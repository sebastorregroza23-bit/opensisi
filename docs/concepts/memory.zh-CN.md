---
title: "内存概述"
summary: "OpenClaw 如何跨会话记住事情"
read_when:
  - 您想要了解内存如何工作
  - 您想要知道要写入哪些内存文件
---

# 内存概述

OpenClaw 通过在代理的工作区中写入**纯 Markdown 文件**来记住事情。
模型只“记住”保存到磁盘的内容——没有隐藏状态。

## 工作原理

您的代理有三个与内存相关的文件：

- **`MEMORY.md`** — 长期记忆。持久的事实、偏好和决策。在每次私信会话开始时加载。
- **`memory/YYYY-MM-DD.md`** — 每日笔记。运行上下文和观察。今天和昨天的笔记会自动加载。
- **`DREAMS.md`**（可选）— 梦境日记和梦境扫描摘要，供人类审查，包括有根据的历史回填条目。

这些文件位于代理工作区中（默认 `~/.openclaw/workspace`）。

<Tip>
如果您希望代理记住某些事情，只需告诉它："记住我更喜欢 TypeScript。"
它会将其写入适当的文件。
</Tip>

## 内存工具

代理有两个用于处理内存的工具：

- **`memory_search`** — 使用语义搜索查找相关笔记，即使措辞与原始内容不同。
- **`memory_get`** — 读取特定的内存文件或行范围。

这两个工具由活动内存插件提供（默认：`memory-core`）。

## 内存 Wiki 配套插件

如果您希望持久内存的行为更像维护的知识库而不仅仅是原始笔记，请使用捆绑的 `memory-wiki` 插件。

`memory-wiki` 将持久知识编译到 wiki 库中，具有：

- 确定的页面结构
- 结构化声明和证据
- 矛盾和新鲜度跟踪
- 生成的仪表板
- 为代理/运行时消费者编译的摘要
- 原生 wiki 工具，如 `wiki_search`、、`wiki_get`、`wiki_apply` 和 `wiki_lint`

它不会替换活动内存插件。活动内存插件仍然负责回忆、提升和梦境。
`memory-wiki` 在其旁边添加了一个丰富的来源知识层。

请参阅 [内存 Wiki](/plugins/memory-wiki)。

## 内存搜索

当配置了嵌入提供商时，`memory_search` 使用**混合搜索**——结合向量相似性（语义含义）和关键字匹配（如 ID 和代码符号等精确术语）。
一旦您拥有任何支持的提供商的 API 密钥，这就可以开箱即用。

<Info>
OpenClaw 会从可用的 API 密钥中自动检测您的嵌入提供商。
如果您配置了 OpenAI、Gemini、Voyage 或 Mistral 密钥，内存搜索会自动启用。
</Info>

有关搜索工作原理、调优选项和提供商设置的详细信息，请参阅 [内存搜索](/concepts/memory-search)。

## 内存后端

<CardGroup cols={3}>
<Card title="内置（默认）" icon="database" href="/concepts/memory-builtin">
基于 SQLite。开箱即用，支持关键字搜索、向量相似性和混合搜索。无需额外依赖。
</Card>
<Card title="QMD" icon="search" href="/concepts/memory-qmd">
本地优先的边车，具有重新排序、查询扩展和索引工作区外目录的能力。
</Card>
<Card title="Honcho" icon="brain" href="/concepts/memory-honcho">
AI 原生跨会话内存，具有用户建模、语义搜索和多代理感知。插件安装。
</Card>
</CardGroup>

## 知识 wiki 层

<CardGroup cols={1}>
<Card title="内存 Wiki" icon="book" href="/plugins/memory-wiki">
将持久内存编译到具有声明、仪表板、桥接模式和 Obsidian 友好工作流的来源丰富的 wiki 库中。
</Card>
</CardGroup>

## 自动内存刷新

在 [压缩](/concepts/compaction) 总结您的对话之前，OpenClaw 会运行一个静默轮次，提醒代理将重要上下文保存到内存文件中。
这默认开启——您不需要配置任何东西。

<Tip>
内存刷新可以防止压缩期间的上下文丢失。
如果您的代理在对话中有重要事实尚未写入文件，它们会在总结之前自动保存。
</Tip>

## 梦境

梦境是内存的可选后台整合过程。它收集短期信号，对候选进行评分，并且只将合格的项目提升到长期记忆（`MEMORY.md`）中。

它设计用于保持长期记忆的高信号：

- **选择加入**：默认禁用。
- **计划**：启用时，`memory-core` 自动管理一个用于完整梦境扫描的定期 cron 作业。
- **阈值**：提升必须通过分数、回忆频率和查询多样性门控。
- **可审查**：阶段摘要和日记条目被写入 `DREAMS.md` 以供人类审查。

有关阶段行为、评分信号和梦境日记详细信息，请参阅 [梦境](/concepts/dreaming)。

## 有根据的回填和实时提升

梦境系统现在有两个密切相关的审查通道：

- **实时梦境** 从 `memory/.dreams/` 下的短期梦境存储工作，是正常深度阶段在决定什么可以升级到 `MEMORY.md` 时使用的。
- **有根据的回填** 将历史 `memory/YYYY-MM-DD.md` 笔记作为独立的日文件读取，并将结构化审查输出写入 `DREAMS.md`。

当您想要重放旧笔记并检查系统认为什么是持久的而无需手动编辑 `MEMORY.md` 时，有根据的回填非常有用。

当您使用：

```bash
openclaw memory rem-backfill --path ./memory --stage-short-term
```

有根据的持久候选不会直接提升。它们被暂存到正常深度阶段已经使用的同一个短期梦境存储中。这意味着：

- `DREAMS.md` 仍然是人类审查表面。
- 短期存储仍然是面向机器的排名表面。
- `MEMORY.md` 仍然只能通过深度提升写入。

如果您认为重放没有用，您可以删除暂存的工件，而不触及普通日记条目或正常回忆状态：

```bash
openclaw memory rem-backfill --rollback
openclaw memory rem-backfill --rollback-short-term
```

## CLI

```bash
openclaw memory status          # 检查索引状态和提供商
openclaw memory search "query"  # 从命令行搜索
openclaw memory index --force   # 重建索引
```

## 进一步阅读

- [内置内存引擎](/concepts/memory-builtin) — 默认 SQLite 后端
- [QMD 内存引擎](/concepts/memory-qmd) — 高级本地优先边车
- [Honcho 内存](/concepts/memory-honcho) — AI 原生跨会话内存
- [内存 Wiki](/plugins/memory-wiki) — 编译的知识库和原生 wiki 工具
- [内存搜索](/concepts/memory-search) — 搜索管道、提供商和调优
- [梦境](/concepts/dreaming) — 从短期回忆到长期记忆的后台提升
- [内存配置参考](/reference/memory-config) — 所有配置旋钮
- [压缩](/concepts/compaction) — 压缩如何与内存交互
