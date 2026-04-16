---
summary: "`openclaw config` 的CLI参考（get/set/unset/file/schema/validate）"
read_when:
  - 你想非交互式地读取或编辑配置
title: "config"
---

# `openclaw config`

用于在`openclaw.json`中非交互式编辑的配置助手：通过路径获取/设置/取消设置/文件/模式/验证值并打印活动配置文件。不带子命令运行以打开配置向导（与`openclaw configure`相同）。

根选项：

- `--section <section>`：当你不带子命令运行`openclaw config`时，可重复的引导设置部分过滤器

支持的引导部分：

- `workspace`
- `model`
- `web`
- `gateway`
- `daemon`
- `channels`
- `plugins`
- `skills`
- `health`

## 示例

```bash
openclaw config file
openclaw config --section model
openclaw config --section gateway --section daemon
openclaw config schema
openclaw config get browser.executablePath
openclaw config set browser.executablePath "/usr/bin/google-chrome"
openclaw config set agents.defaults.heartbeat.every "2h"
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"
openclaw config set channels.discord.token --ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN
openclaw config set secrets.providers.vaultfile --provider-source file --provider-path /etc/openclaw/secrets.json --provider-mode json
openclaw config unset plugins.entries.brave.config.webSearch.apiKey
openclaw config set channels.discord.token --ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN --dry-run
openclaw config validate
openclaw config validate --json
```

### `config schema`

将为`openclaw.json`生成的JSON模式作为JSON打印到stdout。

它包括：

- 当前根配置模式，加上用于编辑器工具的根`$schema`字符串字段
- 控制UI使用的字段`title`和`description`文档元数据
- 当匹配的字段文档存在时，嵌套对象、通配符（`*`）和数组项（`[]`）节点继承相同的`title`/`description`元数据
- 当匹配的字段文档存在时，`anyOf`/`oneOf`/`allOf`分支也继承相同的文档元数据
- 当可以加载运行时清单时，尽力而为的实时插件+通道模式元数据
- 即使当前配置无效，也有一个干净的回退模式

相关运行时RPC：

- `config.schema.lookup`返回一个标准化配置路径，带有浅模式节点（`title`、`description`、`type`、`enum`、`const`、常见边界）、匹配的UI提示元数据和直接子项摘要。在控制UI或自定义客户端中使用它进行路径范围的深入查看。

```bash
openclaw config schema
```

当你想要使用其他工具检查或验证它时，将其管道到文件：

```bash
openclaw config schema > openclaw.schema.json
```

### 路径

路径使用点或括号表示法：

```bash
openclaw config get agents.defaults.workspace
openclaw config get agents.list[0].id
```

使用代理列表索引来定位特定代理：

```bash
openclaw config get agents.list
openclaw config set agents.list[1].tools.exec.node "node-id-or-name"
```

## 值

尽可能将值解析为JSON5；否则将它们视为字符串。使用`--strict-json`来要求JSON5解析。`--json`仍然作为旧别名支持。

```bash
openclaw config set agents.defaults.heartbeat.every "0m"
openclaw config set gateway.port 19001 --strict-json
openclaw config set channels.whatsapp.groups '["*"]' --strict-json
```

`config get <path> --json`将原始值打印为JSON而不是终端格式化文本。

## `config set`模式

`openclaw config set`支持四种赋值样式：

1. 值模式：`openclaw config set <path> <value>`
2. SecretRef构建器模式：

```bash
openclaw config set channels.discord.token \
  --ref-provider default \
  --ref-source env \
  --ref-id DISCORD_BOT_TOKEN
```

3. 提供程序构建器模式（仅`secrets.providers.<alias>`路径）：

```bash
openclaw config set secrets.providers.vault \
  --provider-source exec \
  --provider-command /usr/local/bin/openclaw-vault \
  --provider-arg read \
  --provider-arg openai/api-key \
  --provider-timeout-ms 5000
```

4. 批处理模式（`--batch-json`或`--batch-file`）：

```bash
openclaw config set --batch-json '[
  {
    "path": "secrets.providers.default",
    "provider": { "source": "env" }
  },
  {
    "path": "channels.discord.token",
    "ref": { "source": "env", "provider": "default", "id": "DISCORD_BOT_TOKEN" }
  }
]'
```

```bash
openclaw config set --batch-file ./config-set.batch.json --dry-run
```

策略说明：

- SecretRef赋值在不受支持的运行时可变表面上被拒绝（例如`hooks.token`、`commands.ownerDisplaySecret`、Discord线程绑定webhook令牌和WhatsApp凭据JSON）。参见[SecretRef Credential Surface](/reference/secretref-credential-surface)。

批处理解析始终使用批处理有效负载（`--batch-json`/`--batch-file`）作为事实来源。`--strict-json`/`--json`不会更改批处理解析行为。

JSON路径/值模式仍然支持SecretRefs和提供程序：

```bash
openclaw config set channels.discord.token \
  '{"source":"env","provider":"default","id":"DISCORD_BOT_TOKEN"}' \
  --strict-json

openclaw config set secrets.providers.vaultfile \
  '{"source":"file","path":"/etc/openclaw/secrets.json","mode":"json"}' \
  --strict-json
```

## 提供程序构建器标志

提供程序构建器目标必须使用`secrets.providers.<alias>`作为路径。

通用标志：

- `--provider-source <env|file|exec>`
- `--provider-timeout-ms <ms>`（`file`、`exec`）

环境提供程序（`--provider-source env`）：

- `--provider-allowlist <ENV_VAR>`（可重复）

文件提供程序（`--provider-source file`）：

- `--provider-path <path>`（必需）
- `--provider-mode <singleValue|json>`
- `--provider-max-bytes <bytes>`

执行提供程序（`--provider-source exec`）：

- `--provider-command <path>`（必需）
- `--provider-arg <arg>`（可重复）
- `--provider-no-output-timeout-ms <ms>`
- `--provider-max-output-bytes <bytes>`
- `--provider-json-only`
- `--provider-env <KEY=VALUE>`（可重复）
- `--provider-pass-env <ENV_VAR>`（可重复）
- `--provider-trusted-dir <path>`（可重复）
- `--provider-allow-insecure-path`
- `--provider-allow-symlink-command`

强化的执行提供程序示例：

```bash
openclaw config set secrets.providers.vault \
  --provider-source exec \
  --provider-command /usr/local/bin/openclaw-vault \
  --provider-arg read \
  --provider-arg openai/api-key \
  --provider-json-only \
  --provider-pass-env VAULT_TOKEN \
  --provider-trusted-dir /usr/local/bin \
  --provider-timeout-ms 5000
```

## 试运行

使用`--dry-run`来验证更改而不写入`openclaw.json`。

```bash
openclaw config set channels.discord.token \
  --ref-provider default \
  --ref-source env \
  --ref-id DISCORD_BOT_TOKEN \
  --dry-run

openclaw config set channels.discord.token \
  --ref-provider default \
  --ref-source env \
  --ref-id DISCORD_BOT_TOKEN \
  --dry-run \
  --json

openclaw config set channels.discord.token \
  --ref-provider vault \
  --ref-source exec \
  --ref-id discord/token \
  --dry-run \
  --allow-exec
```

试运行行为：

- 构建器模式：对更改的refs/提供程序运行SecretRef可解析性检查。
- JSON模式（`--strict-json`、`--json`或批处理模式）：运行模式验证加上SecretRef可解析性检查。
- 已知的不受支持的SecretRef目标表面也会运行策略验证。
- 策略检查评估完整的更改后配置，因此父对象写入（例如将`hooks`设置为对象）无法绕过不受支持的表面验证。
- 默认情况下，在试运行期间跳过执行SecretRef检查以避免命令副作用。
- 将`--allow-exec`与`--dry-run`一起使用以选择加入执行SecretRef检查（这可能会执行提供程序命令）。
- `--allow-exec`仅用于试运行，如果在没有`--dry-run`的情况下使用会出错。

`--dry-run --json`打印机器可读报告：

- `ok`：试运行是否通过
- `operations`：评估的赋值数量
- `checks`：模式/可解析性检查是否运行
- `checks.resolvabilityComplete`：可解析性检查是否运行完成（当执行refs被跳过时为false）
- `refsChecked`：在试运行期间实际解析的refs数量
- `skippedExecRefs`：由于未设置`--allow-exec`而跳过的执行refs数量
- `errors`：当`ok=false`时结构化的模式/可解析性失败

### JSON输出形状

```json5
{
  ok: boolean,
  operations: number,
  configPath: string,
  inputModes: ["value" | "json" | "builder", ...],
  checks: {
    schema: boolean,
    resolvability: boolean,
    resolvabilityComplete: boolean,
  },
  refsChecked: number,
  skippedExecRefs: number,
  errors?: [
    {
      kind: "schema" | "resolvability",
      message: string,
      ref?: string, // 存在于可解析性错误
    },
  ],
}
```

成功示例：

```json
{
  "ok": true,
  "operations": 1,
  "configPath": "~/.openclaw/openclaw.json",
  "inputModes": ["builder"],
  "checks": {
    "schema": false,
    "resolvability": true,
    "resolvabilityComplete": true
  },
  "refsChecked": 1,
  "skippedExecRefs": 0
}
```

失败示例：

```json
{
  "ok": false,
  "operations": 1,
  "configPath": "~/.openclaw/openclaw.json",
  "inputModes": ["builder"],
  "checks": {
    "schema": false,
    "resolvability": true,
    "resolvabilityComplete": true
  },
  "refsChecked": 1,
  "skippedExecRefs": 0,
  "errors": [
    {
      "kind": "resolvability",
      "message": "Error: Environment variable \"MISSING_TEST_SECRET\" is not set.",
      "ref": "env:default:MISSING_TEST_SECRET"
    }
  ]
}
```

如果试运行失败：

- `config schema validation failed`：你的更改后配置形状无效；修复路径/值或提供程序/ref对象形状。
- `Config policy validation failed: unsupported SecretRef usage`：将该凭据移回纯文本/字符串输入，并仅在支持的表面上保留SecretRefs。
- `SecretRef assignment(s) could not be resolved`：引用的提供程序/ref当前无法解析（缺少环境变量、无效的文件指针、执行提供程序失败或提供程序/源不匹配）。
- `Dry run note: skipped <n> exec SecretRef resolvability check(s)`：试运行跳过了执行refs；如果你需要执行可解析性验证，请使用`--allow-exec`重新运行。
- 对于批处理模式，修复失败的条目并在写入前重新运行`--dry-run`。

## 子命令

- `config file`：打印活动配置文件路径（从`OPENCLAW_CONFIG_PATH`或默认位置解析）。

编辑后重启网关。

## 验证

在不启动网关的情况下，根据活动模式验证当前配置。

```bash
openclaw config validate
openclaw config validate --json
```
