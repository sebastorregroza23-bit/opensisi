---
summary: "`openclaw wiki`的CLI参考（memory-wiki库状态、搜索、编译、检查、应用、桥接和Obsidian辅助工具）"
read_when:
  - 你想使用memory-wiki CLI
  - 你正在记录或更改`openclaw wiki`
title: "wiki"
---

# `openclaw wiki`

检查和维护`memory-wiki`库。

由捆绑的`memory-wiki`插件提供。

相关：

- [记忆维基插件](/plugins/memory-wiki)
- [记忆概述](/concepts/memory)
- [CLI：memory](/cli/memory)

## 它的用途

当你想要一个编译的知识库时，使用`openclaw wiki`，具有：

- 维基原生搜索和页面读取
- 具有丰富出处的综合
- 矛盾和新鲜度报告
- 从主动记忆插件的桥接导入
- 可选的Obsidian CLI辅助工具

## 常用命令

```bash
openclaw wiki status
openclaw wiki doctor
openclaw wiki init
openclaw wiki ingest ./notes/alpha.md
openclaw wiki compile
openclaw wiki lint
openclaw wiki search "alpha"
openclaw wiki get entity.alpha --from 1 --lines 80

openclaw wiki apply synthesis "Alpha Summary" \
  --body "Short synthesis body" \
  --source-id source.alpha

openclaw wiki apply metadata entity.alpha \
  --source-id source.alpha \
  --status review \
  --question "Still active?"

openclaw wiki bridge import
openclaw wiki unsafe-local import

openclaw wiki obsidian status
openclaw wiki obsidian search "alpha"
openclaw wiki obsidian open syntheses/alpha-summary.md
openclaw wiki obsidian command workspace:quick-switcher
openclaw wiki obsidian daily
```

## 命令

### `wiki status`

检查当前库模式、健康和Obsidian CLI可用性。

当你不确定库是否已初始化、桥接模式是否健康或Obsidian集成是否可用时，首先使用此命令。

### `wiki doctor`

运行维基健康检查并呈现配置或库问题。

典型问题包括：

- 启用了桥接模式但没有公共记忆工件
- 无效或缺失的库布局
- 当期望Obsidian模式时，缺少外部Obsidian CLI

### `wiki init`

创建维基库布局和起始页面。

这会初始化根结构，包括顶级索引和缓存目录。

### `wiki ingest <path-or-url>`

将内容导入到维基源层。

注意：

- URL导入由`ingest.allowUrlIngest`控制
- 导入的源页面在frontmatter中保留出处
- 启用时，自动编译可以在导入后运行

### `wiki compile`

重建索引、相关块、仪表板和编译的摘要。

这会在以下位置写入稳定的机器面向工件：

- `.openclaw-wiki/cache/agent-digest.json`
- `.openclaw-wiki/cache/claims.jsonl`

如果`render.createDashboards`启用，编译还会刷新报告页面。

### `wiki lint`

检查库并报告：

- 结构问题
- 出处差距
- 矛盾
- 未解决的问题
- 低置信度页面/声明
- 过时页面/声明

在有意义的维基更新后运行此命令。

### `wiki search <query>`

搜索维基内容。

行为取决于配置：

- `search.backend`：`shared`或`local`
- `search.corpus`：`wiki`、`memory`或`all`

当你想要维基特定的排名或出处细节时，使用`wiki search`。对于一次广泛的共享召回，当主动记忆插件暴露共享搜索时，更喜欢`openclaw memory search`。

### `wiki get <lookup>`

通过id或相对路径读取维基页面。

示例：

```bash
openclaw wiki get entity.alpha
openclaw wiki get syntheses/alpha-summary.md --from 1 --lines 80
```

### `wiki apply`

应用狭窄的突变，而不进行自由形式的页面手术。

支持的流程包括：

- 创建/更新综合页面
- 更新页面元数据
- 附加源id
- 添加问题
- 添加矛盾
- 更新置信度/状态
- 写入结构化声明

此命令的存在是为了让维基可以安全地演进，而无需手动编辑管理块。

### `wiki bridge import`

从主动记忆插件将公共记忆工件导入到桥接支持的源页面。

当你想要最新导出的记忆工件拉入维基库时，在`bridge`模式下使用此命令。

### `wiki unsafe-local import`

在`unsafe-local`模式下从显式配置的本地路径导入。

这是故意实验性的，仅适用于同一台机器。

### `wiki obsidian ...`

用于在Obsidian友好模式下运行的库的Obsidian辅助命令。

子命令：

- `status`
- `search`
- `open`
- `command`
- `daily`

当`obsidian.useOfficialCli`启用时，这些需要`PATH`上的官方`obsidian` CLI。

## 实用使用指导

- 当出处和页面身份重要时，使用`wiki search` + `wiki get`。
- 使用`wiki apply`而不是手动编辑管理的生成部分。
- 在信任矛盾或低置信度内容之前，使用`wiki lint`。
- 当你想要立即获得新鲜的仪表板和编译摘要时，在批量导入或源更改后使用`wiki compile`。
- 当桥接模式依赖于新导出的记忆工件时，使用`wiki bridge import`。

## 配置关联

`openclaw wiki`的行为由以下内容塑造：

- `plugins.entries.memory-wiki.config.vaultMode`
- `plugins.entries.memory-wiki.config.search.backend`
- `plugins.entries.memory-wiki.config.search.corpus`
- `plugins.entries.memory-wiki.config.bridge.*`
- `plugins.entries.memory-wiki.config.obsidian.*`
- `plugins.entries.memory-wiki.config.render.*`
- `plugins.entries.memory-wiki.config.context.includeCompiledDigestPrompt`

有关完整配置模型，请参见[记忆维基插件](/plugins/memory-wiki)。
