---
summary: "`openclaw plugins` 的CLI参考（list, install, marketplace, uninstall, enable/disable, doctor）"
read_when:
  - 你想安装或管理网关插件或兼容包
  - 你想调试插件加载失败
title: "plugins"
---

# `openclaw plugins`

管理网关插件/扩展、钩子包和兼容包。

相关内容：

- 插件系统：[Plugins](/tools/plugin)
- 包兼容性：[Plugin bundles](/plugins/bundles)
- 插件清单+模式：[Plugin manifest](/plugins/manifest)
- 安全强化：[Security](/gateway/security)

## 命令

```bash
openclaw plugins list
openclaw plugins list --enabled
openclaw plugins list --verbose
openclaw plugins list --json
openclaw plugins install <path-or-spec>
openclaw plugins inspect <id>
openclaw plugins inspect <id> --json
openclaw plugins inspect --all
openclaw plugins info <id>
openclaw plugins enable <id>
openclaw plugins disable <id>
openclaw plugins uninstall <id>
openclaw plugins doctor
openclaw plugins update <id>
openclaw plugins update --all
openclaw plugins marketplace list <marketplace>
openclaw plugins marketplace list <marketplace> --json
```

捆绑插件随OpenClaw一起提供。一些默认启用（例如捆绑模型提供程序、捆绑语音提供程序和捆绑浏览器插件）；其他需要`plugins enable`。

原生OpenClaw插件必须附带带有内联JSON模式的`openclaw.plugin.json`（`configSchema`，即使为空）。兼容包使用它们自己的包清单代替。

`plugins list`显示`Format: openclaw`或`Format: bundle`。详细列表/信息输出还显示包子类型（`codex`、`claude`或`cursor`）加上检测到的包功能。

### 安装

```bash
openclaw plugins install <package>                      # 先ClawHub，然后npm
openclaw plugins install clawhub:<package>              # 仅ClawHub
openclaw plugins install <package> --force              # 覆盖现有安装
openclaw plugins install <package> --pin                # 固定版本
openclaw plugins install <package> --dangerously-force-unsafe-install
openclaw plugins install <path>                         # 本地路径
openclaw plugins install <plugin>@<marketplace>         # 市场
openclaw plugins install <plugin> --marketplace <name>  # 市场（显式）
openclaw plugins install <plugin> --marketplace https://github.com/<owner>/<repo>
```

首先对照ClawHub检查裸包名称，然后是npm。安全说明：像运行代码一样对待插件安装。首选固定版本。

如果配置无效，`plugins install`通常会安全失败并告诉你先运行`openclaw doctor --fix`。唯一有记录的例外是针对显式选择加入`openclaw.install.allowInvalidConfigRecovery`的插件的窄范围捆绑插件恢复路径。

`--force`重用现有安装目标并就地覆盖已安装的插件或钩子包。当你有意从新的本地路径、存档、ClawHub包或npm工件重新安装相同的id时使用它。

`--pin`仅适用于npm安装。它不支持与`--marketplace`一起使用，因为市场安装持久化市场源元数据而不是npm规范。

`--dangerously-force-unsafe-install`是针对内置危险代码扫描器中的误报的紧急选项。它允许安装在即使内置扫描器报告`critical`发现时也继续，但它**不**绕过插件`before_install`钩子策略块，并且**不**绕过扫描失败。

此CLI标志适用于插件安装/更新流程。网关支持的技能依赖项安装使用匹配的`dangerouslyForceUnsafeInstall`请求覆盖，而`openclaw skills install`仍然是一个单独的ClawHub技能下载/安装流程。

`plugins install`也是在`package.json`中公开`openclaw.hooks`的钩子包的安装表面。使用`openclaw hooks`进行过滤的钩子可见性和每个钩子的启用，而不是包安装。

Npm规范是**仅限注册表**（包名+可选的**确切版本**或**dist标签**）。Git/URL/文件规范和semver范围被拒绝。依赖项安装使用`--ignore-scripts`以确保安全。

裸规范和`@latest`保持在稳定轨道上。如果npm将其中任何一个解析为预发布版本，OpenClaw会停止并要求你使用预发布标签（如`@beta`/`@rc`）或确切的预发布版本（如`@1.2.3-beta.4`）明确选择加入。

如果裸安装规范匹配捆绑插件id（例如`diffs`），OpenClaw会直接安装捆绑插件。要安装具有相同名称的npm包，请使用显式作用域规范（例如`@scope/diffs`）。

支持的存档：`.zip`、`.tgz`、`.tar.gz`、`.tar`。

也支持Claude市场安装。

ClawHub安装使用显式`clawhub:<package>`定位器：

```bash
openclaw plugins install clawhub:openclaw-codex-app-server
openclaw plugins install clawhub:openclaw-codex-app-server@1.2.3
```

OpenClaw现在也优先使用ClawHub进行裸npm安全插件规范。它仅在ClawHub没有该包或版本时才回退到npm：

```bash
openclaw plugins install openclaw-codex-app-server
```

OpenClaw从ClawHub下载包存档，检查广告的插件API/最小网关兼容性，然后通过正常存档路径安装它。记录的安装保留其ClawHub源元数据以供以后更新。

当市场名称存在于Claude的本地注册表缓存`~/.claude/plugins/known_marketplaces.json`中时，使用`plugin@marketplace`简写：

```bash
openclaw plugins marketplace list <marketplace-name>
openclaw plugins install <plugin-name>@<marketplace-name>
```

当你想显式传递市场源时，使用`--marketplace`：

```bash
openclaw plugins install <plugin-name> --marketplace <marketplace-name>
openclaw plugins install <plugin-name> --marketplace <owner/repo>
openclaw plugins install <plugin-name> --marketplace https://github.com/<owner>/<repo>
openclaw plugins install <plugin-name> --marketplace ./my-marketplace
```

市场源可以是：

- 来自`~/.claude/plugins/known_marketplaces.json`的Claude已知市场名称
- 本地市场根或`marketplace.json`路径
- GitHub repo简写，如`owner/repo`
- GitHub repo URL，如`https://github.com/owner/repo`
- git URL

对于从GitHub或git加载的远程市场，插件条目必须保留在克隆的市场存储库内。OpenClaw接受来自该存储库的相对路径源，并拒绝来自远程清单的HTTP(S)、绝对路径、git、GitHub和其他非路径插件源。

对于本地路径和存档，OpenClaw自动检测：

- 原生OpenClaw插件（`openclaw.plugin.json`）
- Codex兼容包（`.codex-plugin/plugin.json`）
- Claude兼容包（`.claude-plugin/plugin.json`或默认的Claude组件布局）
- Cursor兼容包（`.cursor-plugin/plugin.json`）

兼容包安装到正常扩展根中，并参与相同的列表/信息/启用/禁用流程。今天，支持包技能、Claude命令技能、Claude `settings.json`默认值、Claude `.lsp.json`/清单声明的`lspServers`默认值、Cursor命令技能和兼容的Codex钩子目录；其他检测到的包功能显示在诊断/信息中，但尚未连接到运行时执行。

### 列表

```bash
openclaw plugins list
openclaw plugins list --enabled
openclaw plugins list --verbose
openclaw plugins list --json
```

使用`--enabled`仅显示已加载的插件。使用`--verbose`从表格视图切换到带有源/来源/版本/激活元数据的每个插件详细行。使用`--json`获取机器可读清单加上注册表诊断。

使用`--link`避免复制本地目录（添加到`plugins.load.paths`）：

```bash
openclaw plugins install -l ./my-plugin
```

`--force`不支持与`--link`一起使用，因为链接安装重用源路径而不是复制托管安装目标。

在npm安装上使用`--pin`将已解析的确切规范（`name@version`）保存在`plugins.installs`中，同时保持默认行为未固定。

### 卸载

```bash
openclaw plugins uninstall <id>
openclaw plugins uninstall <id> --dry-run
openclaw plugins uninstall <id> --keep-files
```

`uninstall`从`plugins.entries`、`plugins.installs`、插件允许列表和适用时的链接`plugins.load.paths`条目中删除插件记录。对于活动记忆插件，记忆插槽重置为`memory-core`。

默认情况下，卸载还会删除活动状态目录插件根下的插件安装目录。使用`--keep-files`将文件保留在磁盘上。

`--keep-config`作为`--keep-files`的弃用别名支持。

### 更新

```bash
openclaw plugins update <id-or-npm-spec>
openclaw plugins update --all
openclaw plugins update <id-or-npm-spec> --dry-run
openclaw plugins update @openclaw/voice-call@beta
openclaw plugins update openclaw-codex-app-server --dangerously-force-unsafe-install
```

更新适用于`plugins.installs`中的跟踪安装和`hooks.internal.installs`中的跟踪钩子包安装。

当你传递插件id时，OpenClaw会重用该插件的记录安装规范。这意味着之前存储的dist标签（如`@beta`）和确切固定版本会在以后的`update <id>`运行中继续使用。

对于npm安装，你还可以传递带有dist标签或确切版本的显式npm包规范。OpenClaw将该包名称解析回跟踪的插件记录，更新该已安装的插件，并记录新的npm规范以供将来基于id的更新。

当存在存储的完整性哈希并且获取的工件哈希发生变化时，OpenClaw会打印警告并在继续之前要求确认。在CI/非交互式运行中使用全局`--yes`绕过提示。

`--dangerously-force-unsafe-install`在`plugins update`上也可用，作为插件更新期间内置危险代码扫描误报的紧急覆盖。它仍然不绕过插件`before_install`策略块或扫描失败阻止，并且它仅适用于插件更新，而不适用于钩子包更新。

### 检查

```bash
openclaw plugins inspect <id>
openclaw plugins inspect <id> --json
```

单个插件的深度内省。显示身份、加载状态、源、注册的功能、钩子、工具、命令、服务、网关方法、HTTP路由、策略标志、诊断、安装元数据、包功能以及任何检测到的MCP或LSP服务器支持。

每个插件按其在运行时实际注册的内容进行分类：

- **plain-capability** — 一种功能类型（例如仅提供程序插件）
- **hybrid-capability** — 多种功能类型（例如文本+语音+图像）
- **hook-only** — 仅钩子，无功能或表面
- **non-capability** — 工具/命令/服务但无功能

有关功能模型的更多信息，请参见[Plugin shapes](/plugins/architecture#plugin-shapes)。

`--json`标志输出适合脚本和审计的机器可读报告。

`inspect --all`呈现一个包含形状、功能种类、兼容性通知、包功能和钩子摘要列的车队范围表格。

`info`是`inspect`的别名。

### 诊断

```bash
openclaw plugins doctor
```

`doctor`报告插件加载错误、清单/发现诊断和兼容性通知。当一切都干净时，它会打印`No plugin issues detected.`

### 市场

```bash
openclaw plugins marketplace list <source>
openclaw plugins marketplace list <source> --json
```

市场列表接受本地市场路径、`marketplace.json`路径、GitHub简写（如`owner/repo`）、GitHub repo URL或git URL。`--json`打印已解析的源标签加上已解析的市场清单和插件条目。
