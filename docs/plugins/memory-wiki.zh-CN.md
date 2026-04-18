---
summary: "memory-wiki：具有出处、声明、仪表板和桥接模式的编译知识库"
read_when:
  - 你想要除了简单的MEMORY.md笔记之外的持久知识
  - 你正在配置捆绑的memory-wiki插件
  - 你想了解wiki_search、wiki_get或桥接模式
title: "记忆维基"
---

# 记忆维基

`memory-wiki`是一个捆绑的插件，它将持久记忆转换为编译的知识库。

它**不会**替换主动记忆插件。主动记忆插件仍然拥有召回、提升、索引和做梦功能。`memory-wiki`位于它旁边，并将持久知识编译成具有确定性页面、结构化声明、出处、仪表板和机器可读摘要的可导航维基。

当你希望记忆的行为更像一个维护的知识层而不是一堆Markdown文件时，使用它。

## 它添加了什么

- 具有确定性页面布局的专用维基库
- 结构化声明和证据元数据，而不仅仅是散文
- 页面级出处、置信度、矛盾和未解决问题
- 为代理/运行时消费者编译的摘要
- 维基原生搜索/获取/应用/检查工具
- 可选的桥接模式，从主动记忆插件导入公共工件
- 可选的Obsidian友好渲染模式和CLI集成

## 它如何与记忆配合

可以这样想：

| 层                                           | 拥有                                                                 |
| -------------------------------------------- | -------------------------------------------------------------------- |
| 主动记忆插件（`memory-core`、QMD、Honcho等） | 召回、语义搜索、提升、做梦、记忆运行时                               |
| `memory-wiki`                                | 编译的维基页面、具有丰富出处的综合、仪表板、维基特定的搜索/获取/应用 |

如果主动记忆插件暴露共享的召回工件，OpenClaw可以使用`memory_search corpus=all`在一次传递中搜索两个层。

当你需要维基特定的排名、出处或直接页面访问时，请使用维基原生工具。

## 推荐的混合模式

本地优先设置的强默认值是：

- QMD作为召回和广泛语义搜索的主动记忆后端
- `bridge`模式下的`memory-wiki`用于持久的综合知识页面

这种分离效果很好，因为每个层都保持专注：

- QMD保持原始笔记、会话导出和额外集合可搜索
- `memory-wiki`编译稳定的实体、声明、仪表板和源页面

实用规则：

- 当你想要一次广泛的召回遍历整个记忆时，使用`memory_search`
- 当你想要具有出处感知的维基结果时，使用`wiki_search`和`wiki_get`
- 当你想要共享搜索跨越两个层时，使用`memory_search corpus=all`

如果桥接模式报告零导出的工件，主动记忆插件当前还没有暴露公共桥接输入。先运行`openclaw wiki doctor`，然后确认主动记忆插件支持公共工件。

## 库模式

`memory-wiki`支持三种库模式：

### `isolated`

自己的库，自己的源，不依赖`memory-core`。

当你希望维基成为自己的策划知识存储时，使用此模式。

### `bridge`

通过公共插件SDK接缝从主动记忆插件读取公共记忆工件和记忆事件。

当你希望维基编译和组织记忆插件的导出工件而不深入到私有插件内部时，使用此模式。

桥接模式可以索引：

- 导出的记忆工件
- 梦境报告
- 每日笔记
- 记忆根文件
- 记忆事件日志

### `unsafe-local`

明确的本地私有路径的同机逃生舱口。

此模式是故意实验性的和不可移植的。仅当你理解信任边界并特别需要桥接模式无法提供的本地文件系统访问时，才使用它。

## 库布局

插件初始化一个这样的库：

```text
<vault>/
  AGENTS.md
  WIKI.md
  index.md
  inbox.md
  entities/
  concepts/
  syntheses/
  sources/
  reports/
  _attachments/
  _views/
  .openclaw-wiki/
```

管理的内容保持在生成的块内。人类笔记块被保留。

主要页面组是：

- `sources/`用于导入的原材料和桥接支持的页面
- `entities/`用于持久的事物、人员、系统、项目和对象
- `concepts/`用于想法、抽象、模式和策略
- `syntheses/`用于编译的摘要和维护的汇总
- `reports/`用于生成的仪表板

## 结构化声明和证据

页面可以携带结构化的`claims` frontmatter，而不仅仅是自由形式的文本。

每个声明可以包括：

- `id`
- `text`
- `status`
- `confidence`
- `evidence[]`
- `updatedAt`

证据条目可以包括：

- `sourceId`
- `path`
- `lines`
- `weight`
- `note`
- `updatedAt`

这就是使维基更像一个信念层而不是被动的笔记转储的原因。声明可以被跟踪、评分、争辩并追溯到源。

## 编译管道

编译步骤读取维基页面，归一化摘要，并在以下位置发出稳定的机器面向工件：

- `.openclaw-wiki/cache/agent-digest.json`
- `.openclaw-wiki/cache/claims.jsonl`

这些摘要的存在是为了让代理和运行时代码不必抓取Markdown页面。

编译输出还支持：

- 用于搜索/获取流程的首次通过维基索引
- 声明id回到拥有页面的查找
- 紧凑提示补充
- 报告/仪表板生成

## 仪表板和健康报告

当`render.createDashboards`启用时，编译在`reports/`下维护仪表板。

内置报告包括：

- `reports/open-questions.md`
- `reports/contradictions.md`
- `reports/low-confidence.md`
- `reports/claim-health.md`
- `reports/stale-pages.md`

这些报告跟踪以下内容：

- 矛盾笔记集群
- 竞争声明集群
- 缺少结构化证据的声明
- 低置信度页面和声明
- 过时或未知新鲜度
- 具有未解决问题的页面

## 搜索和检索

`memory-wiki`支持两个搜索后端：

- `shared`：在可用时使用共享记忆搜索流程
- `local`：在本地搜索维基

它还支持三个语料库：

- `wiki`
- `memory`
- `all`

重要行为：

- `wiki_search`和`wiki_get`在可能时使用编译摘要作为首次通过
- 声明id可以解析回拥有页面
- 争辩/过时/新鲜的声明影响排名
- 出处标签可以在结果中保留

实用规则：

- 使用`memory_search corpus=all`进行一次广泛的召回
- 当你关心维基特定的排名、出处或页面级信念结构时，使用`wiki_search` + `wiki_get`

## 代理工具

插件注册这些工具：

- `wiki_status`
- `wiki_search`
- `wiki_get`
- `wiki_apply`
- `wiki_lint`

它们做什么：

- `wiki_status`：当前库模式、健康、Obsidian CLI可用性
- `wiki_search`：搜索维基页面，以及在配置时搜索共享记忆语料库
- `wiki_get`：通过id/path读取维基页面或回退到共享记忆语料库
- `wiki_apply`：狭窄的综合/元数据突变，没有自由形式的页面手术
- `wiki_lint`：结构检查、出处差距、矛盾、未解决问题

插件还注册非排他性的记忆语料库补充，因此当主动记忆插件支持语料库选择时，共享的`memory_search`和`memory_get`可以到达维基。

## 提示和上下文行为

当`context.includeCompiledDigestPrompt`启用时，记忆提示部分从`agent-digest.json`附加一个紧凑的编译快照。

该快照是故意小的和高信号的：

- 仅顶级页面
- 仅顶级声明
- 矛盾计数
- 问题计数
- 置信度/新鲜度限定符

这是选择性加入的，因为它会改变提示形状，并且主要对显式消耗记忆补充的上下文引擎或旧提示组装有用。

## 配置

在`plugins.entries.memory-wiki.config`下放置配置：

```json5
{
  plugins: {
    entries: {
      "memory-wiki": {
        enabled: true,
        config: {
          vaultMode: "isolated",
          vault: {
            path: "~/.openclaw/wiki/main",
            renderMode: "obsidian",
          },
          obsidian: {
            enabled: true,
            useOfficialCli: true,
            vaultName: "OpenClaw Wiki",
            openAfterWrites: false,
          },
          bridge: {
            enabled: false,
            readMemoryArtifacts: true,
            indexDreamReports: true,
            indexDailyNotes: true,
            indexMemoryRoot: true,
            followMemoryEvents: true,
          },
          ingest: {
            autoCompile: true,
            maxConcurrentJobs: 1,
            allowUrlIngest: true,
          },
          search: {
            backend: "shared",
            corpus: "wiki",
          },
          context: {
            includeCompiledDigestPrompt: false,
          },
          render: {
            preserveHumanBlocks: true,
            createBacklinks: true,
            createDashboards: true,
          },
        },
      },
    },
  },
}
```

关键切换：

- `vaultMode`：`isolated`、`bridge`、`unsafe-local`
- `vault.renderMode`：`native`或`obsidian`
- `bridge.readMemoryArtifacts`：导入主动记忆插件公共工件
- `bridge.followMemoryEvents`：在桥接模式中包括事件日志
- `search.backend`：`shared`或`local`
- `search.corpus`：`wiki`、`memory`或`all`
- `context.includeCompiledDigestPrompt`：将紧凑摘要快照附加到记忆提示部分
- `render.createBacklinks`：生成确定性的相关块
- `render.createDashboards`：生成仪表板页面

### 示例：QMD + 桥接模式

当你想要QMD用于召回和`memory-wiki`用于维护的知识层时，使用此设置：

```json5
{
  memory: {
    backend: "qmd",
      "memory-wiki": {
        enabled: true,
        config: {
          vaultMode: "bridge",
          bridge: {
            enabled: true,
            readMemoryArtifacts: true,
            indexDreamReports: true,
            indexDailyNotes: true,
            indexMemoryRoot: true,
            followMemoryEvents: true,
          },
          search: {
            backend: "shared",
            corpus: "all",
          },
          context: {
            includeCompiledDigestPrompt: false,
          },
        },
      },
    },
  },
}
```

这保持：

- QMD负责主动记忆召回
- `memory-wiki`专注于编译的页面和仪表板
- 提示形状不变，直到你故意启用编译摘要提示

## CLI

`memory-wiki`还暴露顶级CLI表面：

```bash
openclaw wiki status
openclaw wiki doctor
openclaw wiki init
openclaw wiki ingest ./notes/alpha.md
openclaw wiki compile
openclaw wiki lint
openclaw wiki search "alpha"
openclaw wiki get entity.alpha
openclaw wiki apply synthesis "Alpha Summary" --body "..." --source-id source.alpha
openclaw wiki bridge import
openclaw wiki obsidian status
```

有关完整命令参考，请参见[CLI：wiki](/cli/wiki)。

## Obsidian支持

当`vault.renderMode`是`obsidian`时，插件写入Obsidian友好的Markdown，并可以可选地使用官方`obsidian` CLI。

支持的工作流包括：

- 状态探测
- 库搜索
- 打开页面
- 调用Obsidian命令
- 跳转到每日笔记

这是可选的。维基在没有Obsidian的原生模式下仍然有效。

## 推荐工作流

1. 保持你的主动记忆插件用于召回/提升/做梦。
2. 启用`memory-wiki`。
3. 从`isolated`模式开始，除非你明确想要桥接模式。
4. 当出处重要时，使用`wiki_search` / `wiki_get`。
5. 使用`wiki_apply`进行狭窄的综合或元数据更新。
6. 在有意义的更改后运行`wiki_lint`。
7. 如果你想要过时/矛盾可见性，开启仪表板。

## 相关文档

- [记忆概述](/concepts/memory)
- [CLI：memory](/cli/memory)
- [CLI：wiki](/cli/wiki)
- [插件SDK概述](/plugins/sdk-overview)
