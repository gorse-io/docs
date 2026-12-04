---
icon: terminal
---

# Gorse CLI

::: warning

CLI 正在开发中， 命令可能会在以后的版本中更改。欢迎贡献代码：https://github.com/gorse-io/cli

:::

[![GitHub release](https://img.shields.io/github/v/release/gorse-io/cli)](https://github.com/gorse-io/cli/releases/latest)[![GitHub downloads](https://img.shields.io/github/downloads/gorse-io/cli/total)](https://github.com/gorse-io/cli/releases)[![npm version](https://img.shields.io/npm/v/%40gorse%2Fcli)](https://www.npmjs.com/package/@gorse/cli)[![npm downloads](https://img.shields.io/npm/dm/%40gorse%2Fcli)](https://www.npmjs.com/package/@gorse/cli)

`gorse-cli` 是用于管理 Gorse 实例的命令行工具。它把常见的操作集成到终端中，包括查看实例统计信息与任务进度、管理用户/物品/反馈数据、JSONL 导入导出、预览推荐结果、配置推荐流程，以及二进制数据备份和恢复。

## 安装

::: code-tabs#install

@tab:active Linux/macOS

```bash
curl -fsSL https://gorse.io/install.sh | sh
```

@tab Windows

```powershell
irm https://gorse.io/install.ps1 | iex
```

@tab Homebrew

```bash
brew tap gorse-io/tap
brew install gorse-cli
```

@tab Scoop

```powershell
scoop bucket add gorse https://github.com/gorse-io/scoop-bucket
scoop install gorse-cli
```

@tab npm

```bash
npm install -g @gorse/cli
```

@tab Nix

```bash
nix profile install github:gorse-io/cli
```

@tab Go

```bash
go install github.com/gorse-io/cli@latest
```

:::

Bash 安装脚本支持 AMD64、ARM64、Loong64 和 RISCV64 架构的 Linux，以及 ARM64 架构的 macOS。PowerShell 安装脚本支持 AMD64 和 ARM64 架构的 Windows。运行 `gorse-cli --version` 可验证安装结果。

## Shell 自动补全

将 `<shell>` 替换为 `bash`、`zsh`、`fish` 或 `powershell`，运行以下命令查看自动补全的配置说明：

```bash
gorse-cli completion <shell> --help
```

## 认证

大多数命令都需要 Gorse master 节点的 HTTP 地址和管理员 API 密钥。你可以通过以下三种方式提供认证信息。地址和密钥会按优先级分别解析：命令行参数 > 环境变量 > `--application` 指定的实例 > 当前保存的实例。

### 保存实例

实例配置会把 master 节点地址和 API 密钥保存到系统密钥环，并将其设为当前实例：

```bash
gorse-cli application add local --endpoint http://localhost:8088
```

如果未传入 `--api-key` 且未设置 `GORSE_ADMIN_API_KEY`，命令会提示输入 API 密钥。实例名称允许包含字母、数字、`_`、`.` 和 `-`。后续命令会自动使用当前实例：

```bash
gorse-cli application current
gorse-cli stats
```

管理已保存的实例：

```bash
gorse-cli application list
gorse-cli application use local
gorse-cli application delete local
```

如果只想对单条命令指定某个已保存的实例而不切换当前实例，可传入 `--application`：

```bash
gorse-cli stats --application local
```

### 使用环境变量

```bash
export GORSE_ADMIN_ENDPOINT=http://localhost:8088
export GORSE_ADMIN_API_KEY=<api-key>

gorse-cli stats
```

### 在单次命令中传入认证信息

```bash
gorse-cli stats \
  --endpoint http://localhost:8088 \
  --api-key <api-key>
```

## 实例和任务状态

使用以下命令查看实例统计信息和后台任务进度：

```bash
# 查看全局统计信息
gorse-cli stats

# 查看任务进度
gorse-cli ps
```

`stats` 会输出二进制版本、server 和 worker 节点数、用户/物品/标签/反馈统计，以及模型评分和更新时间。`ps` 会列出各任务的状态、进度条（或错误信息）以及起止时间。

## 数据管理

可以直接在终端中管理用户、物品和反馈数据。

### 用户

```bash
# 列出用户（默认 10 条）
gorse-cli user list -n 20

# 查看单个用户
gorse-cli user get <user-id>

# 添加用户
gorse-cli user add <user-id> --labels '{"language":"zh"}' --comment "活跃用户"

# 更新用户字段
gorse-cli user update <user-id> --comment "订阅用户"

# 删除用户（必须携带 --yes）
gorse-cli user delete <user-id> --yes
```

### 物品

```bash
# 列出物品（默认 10 条）
gorse-cli item list -n 20

# 按关键词搜索物品
gorse-cli item list release notes -n 10

# 查看单个物品
gorse-cli item get <item-id>

# 列出物品类别
gorse-cli item categories

# 添加物品
gorse-cli item add <item-id> \
  --category news \
  --category tech \
  --labels '{"tags":["go"]}' \
  --timestamp 2026-01-01T00:00:00Z \
  --comment "发布说明"

# 更新物品字段
gorse-cli item update <item-id> --category tech --is-hidden=false

# 删除物品（必须携带 --yes）
gorse-cli item delete <item-id> --yes
```

列出用户或物品时，如果还有下一页，终端会打印带有 `--cursor` 的 `Next page:` 命令提示（若命令行传入了 `--api-key`，提示中会以 `YOUR_API_KEY` 脱敏显示）。使用 `item list [query...]` 搜索物品时不支持 `--cursor`。

执行 `user update` 和 `item update` 时至少需要提供一个更新参数，未指定的字段会保持不变：

- `--labels` 会替换整个 JSON 值；使用 `{}` 或 `[]` 清空标签（不支持传 `null`）。
- 传入空的 `--comment ""` 可清空备注。
- 对于物品，重复传入 `--category` 会替换全部类别；仅传入 `--category ""` 会清空所有类别。
- 使用 `--is-hidden` 可控制是否将物品从推荐结果中隐藏，使用 `--timestamp` 可设置 RFC3339 格式的时间戳。

### 反馈

```bash
# 查看最新反馈记录（按时间倒序，默认 10 条）
gorse-cli feedback list -n 20

# 按用户、物品或类型过滤反馈
gorse-cli feedback list --user <user-id>
gorse-cli feedback list --item <item-id>
gorse-cli feedback list --type like --user <user-id> --item <item-id>

# 添加反馈（value 默认为 1，timestamp 默认为当前时间）
gorse-cli feedback add like <user-id> <item-id> \
  --value 2 \
  --labels '{"source":"web"}' \
  --timestamp 2026-01-01T12:00:00Z

# 删除反馈（必须携带 --yes）
gorse-cli feedback delete like <user-id> <item-id> --yes
```

### 导入和导出 JSONL

`user`、`item` 和 `feedback` 均支持以 JSON Lines（JSONL）格式执行 `import [file]` 和 `export [file]`。省略 `[file]` 或传入 `-` 表示从标准输入读取或写入标准输出。

```bash
# 导出到文件或标准输出
gorse-cli user export users.jsonl
gorse-cli item export - > items.jsonl

# 从文件或标准输入导入
gorse-cli user import users.jsonl
cat feedback.jsonl | gorse-cli feedback import
```

`export` 若指定已有文件会覆盖写入。`import` 会替换相同主键的已有记录；如果后续批次导入失败，服务端已完成写入的批次不会回滚。

## 推荐预览

`recommend` 命令可以在终端中预览推荐结果。

```bash
# 最新物品，可按分类过滤
gorse-cli recommend latest -n 10 --category news

# 指定名称的非个性化推荐（可传入 --user-id 过滤该用户已读物品）
gorse-cli recommend non-personalized popular -n 10 --user-id <user-id>

# 使用默认推荐流程给用户推荐物品
gorse-cli recommend item-to-user <user-id> -n 10

# 使用指定推荐器（及可选配置名称）给用户推荐物品
gorse-cli recommend item-to-user <user-id> collaborative -n 10
gorse-cli recommend item-to-user <user-id> non-personalized popular -n 10

# 相似物品和相似用户
gorse-cli recommend item-to-item similar <item-id> -n 10
gorse-cli recommend user-to-user similar <user-id> -n 10
```

所有返回物品的 `recommend` 命令（`latest`、`non-personalized`、`item-to-user` 和 `item-to-item`）均支持重复传入 `--category` 按多个类别过滤：

```bash
gorse-cli recommend item-to-user <user-id> --category news --category sports
```

## 流程配置

使用 `pipeline` 命令查看、更新或重置 Gorse 配置中的 `recommend` 部分。输出格式为 YAML，所有配置变更都会由 master 节点进行校验。

### 全局与分段设置

```bash
# 以 YAML 输出当前推荐流程配置
gorse-cli pipeline get

# 更新全局推荐设置
gorse-cli pipeline update --cache-size 1000 --cache-expire 24h --context-size 100 --active-user-ttl 30
```

各个单段配置均支持 `get` 和 `update`：

| 配置段 | 主要 `update` 参数 |
| --- | --- |
| `data-source` | `--positive-feedback-type`、`--negative-feedback-type`、`--read-feedback-type`（可重复），`--positive-feedback-ttl`，`--item-ttl` |
| `search` | `--column`（可重复） |
| `collaborative` | `--type`（`none` 或 `mf`），`--fit-period`，`--fit-epoch`，`--optimize-period`，`--optimize-trials` |
| `ranker` | `--type`（`none`、`fm`、`reranker` 或 `decision`），`--recommender`（可重复），`--cache-expire`，`--fit-period`，`--fit-epoch`，`--optimize-period`，`--optimize-trials`，`--early-stopping-patience`，`--reranker-*`，`--decision-*` |
| `fallback` | `--recommender`（可重复） |
| `replacement` | `--enable-replacement`，`--positive-replacement-decay`，`--read-replacement-decay` |

对于可重复列表参数（`--positive-feedback-type`、`--negative-feedback-type`、`--read-feedback-type`、`--column` 和 `--recommender`），仅传入单个空值（`""`）会清空该列表。

```bash
# 查看并更新数据源设置
gorse-cli pipeline data-source get
gorse-cli pipeline data-source update --positive-feedback-type like --item-ttl 72

# 配置协同过滤
gorse-cli pipeline collaborative update --type mf --fit-period 1h --fit-epoch 100

# 配置排序器和兜底推荐器顺序
gorse-cli pipeline ranker update --type fm --recommender collaborative --recommender item-to-item/similar
gorse-cli pipeline fallback update --recommender non-personalized/popular --recommender latest
```

### 命名推荐器

以下四类命名推荐器均支持 `list`、`get <name>`、`add <name>`、`update <name>` 和 `delete <name>`：

| 分组 | 参数 |
| --- | --- |
| `non-personalized` | `--score`（`add` 时必填），`--filter` |
| `item-to-item` | `--type`（`embedding`、`tags`、`users` 或 `auto`，`add` 时必填），`--column` |
| `user-to-user` | `--type`（`embedding`、`tags`、`items` 或 `auto`，`add` 时必填），`--column` |
| `external` | `--script` 或 `--script-file`（互斥，`add` 时二选一必填） |

```bash
# 添加、查看、更新和删除命名推荐器
gorse-cli pipeline item-to-item add similar --type auto
gorse-cli pipeline item-to-item list
gorse-cli pipeline item-to-item get similar
gorse-cli pipeline item-to-item update similar --type tags --column item.Labels.tags
gorse-cli pipeline item-to-item delete similar
```

添加命名推荐器不会自动修改显式配置的 `ranker` 或 `fallback` 推荐器列表；如需在其中使用，请在更新列表时填入完整引用名（例如 `item-to-item/similar`、`non-personalized/popular`、`user-to-user/similar` 或 `external/custom`）。由于推荐流程更新采用“读取-修改-写回”方式，请避免多个客户端同时修改。

### 重置流程

把推荐流程重置为配置文件中的默认值：

```bash
gorse-cli pipeline reset
```

::: warning
`pipeline reset` 会使用配置文件默认值覆盖当前推荐流程设置。命令会在执行前请求确认（`[y/N]`）。
:::

## 备份和恢复

把所有 Gorse 数据导出为二进制备份文件（若目标文件已存在会先清空覆盖）：

```bash
gorse-cli dump backup.bin
```

从二进制备份文件恢复数据：

```bash
gorse-cli restore backup.bin
```

::: warning
`restore` 会覆盖现有用户、物品、反馈和缓存数据。命令会在恢复前请求确认（`[y/N]`），恢复完成后输出已恢复的记录数和耗时。
:::

## 命令参考

| 命令 | 说明 |
| --- | --- |
| `gorse-cli application add <name>` | 添加或更新保存的实例 |
| `gorse-cli application list` | 列出保存的实例 |
| `gorse-cli application use <name>` | 切换当前实例 |
| `gorse-cli application current` | 显示当前实例 |
| `gorse-cli application delete <name>` | 删除保存的实例 |
| `gorse-cli stats` | 显示全局统计信息 |
| `gorse-cli ps` | 列出任务进度 |
| `gorse-cli user list` | 列出用户 |
| `gorse-cli user get <user-id>` | 显示单个用户 |
| `gorse-cli user add <user-id>` | 添加用户 |
| `gorse-cli user update <user-id>` | 更新用户字段 |
| `gorse-cli user delete <user-id> --yes` | 删除用户 |
| `gorse-cli user import [file]` | 从 JSONL 导入用户 |
| `gorse-cli user export [file]` | 将用户导出为 JSONL |
| `gorse-cli item list [query...]` | 列出或搜索物品 |
| `gorse-cli item get <item-id>` | 显示单个物品 |
| `gorse-cli item add <item-id>` | 添加物品 |
| `gorse-cli item update <item-id>` | 更新物品字段 |
| `gorse-cli item delete <item-id> --yes` | 删除物品 |
| `gorse-cli item categories` | 列出物品类别 |
| `gorse-cli item import [file]` | 从 JSONL 导入物品 |
| `gorse-cli item export [file]` | 将物品导出为 JSONL |
| `gorse-cli feedback list` | 列出或过滤反馈 |
| `gorse-cli feedback add <feedback-type> <user-id> <item-id>` | 添加反馈 |
| `gorse-cli feedback delete <feedback-type> <user-id> <item-id> --yes` | 删除反馈 |
| `gorse-cli feedback import [file]` | 从 JSONL 导入反馈 |
| `gorse-cli feedback export [file]` | 将反馈导出为 JSONL |
| `gorse-cli recommend latest` | 获取最新物品 |
| `gorse-cli recommend non-personalized <name>` | 获取非个性化推荐 |
| `gorse-cli recommend item-to-user <user-id> [recommender] [name]` | 给用户推荐物品 |
| `gorse-cli recommend item-to-item <name> <item-id>` | 获取相似物品 |
| `gorse-cli recommend user-to-user <name> <user-id>` | 获取相似用户 |
| `gorse-cli pipeline get` | 以 YAML 输出推荐流程配置 |
| `gorse-cli pipeline update` | 更新全局推荐设置 |
| `gorse-cli pipeline reset` | 重置推荐流程为文件默认值 |
| `gorse-cli pipeline <section> {get\|update}` | 查看或更新 `data-source`、`search`、`collaborative`、`ranker`、`fallback` 或 `replacement` |
| `gorse-cli pipeline <group> {list\|get\|add\|update\|delete}` | 管理 `non-personalized`、`item-to-item`、`user-to-user` 或 `external` 推荐器 |
| `gorse-cli dump <file>` | 把所有 Gorse 数据导出为二进制备份 |
| `gorse-cli restore <file>` | 从二进制备份恢复 Gorse 数据 |
| `gorse-cli completion <shell>` | 生成 Shell 自动补全脚本 |

运行 `gorse-cli <command> --help` 查看具体命令的参数和示例。
