[English](README.md) | 简体中文

# Oh My Blueprint · OMBP

[![Go CI and release](https://github.com/bingooyong/Oh-My-Blueprint/actions/workflows/ci-release.yml/badge.svg?branch=main)](https://github.com/bingooyong/Oh-My-Blueprint/actions/workflows/ci-release.yml)
[![Release](https://img.shields.io/github/v/release/bingooyong/Oh-My-Blueprint)](https://github.com/bingooyong/Oh-My-Blueprint/releases/latest)
[![Go Version](https://img.shields.io/github/go-mod/go-version/bingooyong/Oh-My-Blueprint)](go.mod)
[![License: MIT](https://img.shields.io/github/license/bingooyong/Oh-My-Blueprint)](LICENSE)

**Agent Engineering Blueprint — One Blueprint. Every Agent.**

OMBP（`ombp`）是本地优先的 AI Agent 工程初始化与规则治理工具。它根据工程文件生成可追溯画像，匹配版本化工程规则，并生成项目指令（面向 Codex 的 `AGENTS.md`）以及记录每条规则来源的锁文件。

当前发布版本为 [`v0.1.0`](https://github.com/bingooyong/Oh-My-Blueprint/releases/tag/v0.1.0)。目前提供离线扫描、规则解析/渲染、项目初始化、受保护应用、静态 Check 和显式恢复切片。完整 MVP、Update/Audit、多 Agent 适配、Skills、AI 和企业治理按 [Trellis 实施 DAG](docs/implementation/task-dag.json)继续推进。命令帮助只展示真实可用入口，未实现功能不提供成功占位。

## 功能

- **离线静态扫描。** `ombp scan` 只读取受限的声明文件，不执行项目脚本，不访问网络或模型，不读取凭证内容。返回的命令是静态声明/候选，执行状态为 `NOT_RUN`。未知或超预算结果不会升级为完整确认。
- **版本化规则。** `ombp rules list`、`ombp rules show <id>` 和 `ombp rules validate` 用于查看内置规则集和项目自定义规则。
- **项目初始化。** `ombp init` 生成 `AGENTS.md`、`.ombp/profile.json`、`.ombp/project.yaml` 和 `.ombp/lock.yaml`。只有全部改动都是创建文件时才自动应用，更新已有文件需要审阅计划。
- **预览与计划。** `--dry-run` 和 `--print-diff` 预览改动而不写文件。`--plan-out` 保存计划，`--apply --plan` 应用已审阅的计划。
- **静态检查。** `ombp check --ci` 检查已锁定规则和当前静态项目证据。
- **诊断与画像。** `ombp doctor` 诊断本地平台和项目配置，`ombp profile` 读取已保存的项目画像，`ombp diff` 预览计划中的改动。
- **显式恢复。** `ombp recover` 审阅并在授权后恢复未完成的本地文件事务，或移除孤立的写入锁。

目前只实现了 `codex` 适配器，`--agent` 传入其他值会被拒绝。

## 安装

### 下载发布包

从[最新 Release](https://github.com/bingooyong/Oh-My-Blueprint/releases/latest)下载对应平台的归档和 `checksums.txt`：

| 平台 | 架构 | 归档 |
| --- | --- | --- |
| Linux | amd64、arm64 | `ombp_<version>_linux_<arch>.tar.gz` |
| macOS | amd64、arm64 | `ombp_<version>_darwin_<arch>.tar.gz` |
| Windows | amd64、arm64 | `ombp_<version>_windows_<arch>.zip` |

把归档和 `checksums.txt` 下载到同一目录后校验：

```sh
sha256sum -c checksums.txt        # Linux
shasum -a 256 -c checksums.txt    # macOS
```

解压后把 `ombp`（或 `ombp.exe`）放到 `PATH`。每个归档还包含 `LICENSE`。发布包中的二进制会报告发布版本，例如 `0.1.0`。

### 从源码构建

构建需要 Go 1.25 或更高版本（[`go.mod`](go.mod) 声明的最低版本）。Go module 为 `github.com/bingooyong/oh-my-blueprint`。

```sh
git clone https://github.com/bingooyong/Oh-My-Blueprint.git
cd Oh-My-Blueprint
make build
./build/ombp version --format json
```

从源码安装到 `GOBIN` 时，可在仓库中运行 `go install ./cmd/ombp`，或运行 `go install github.com/bingooyong/oh-my-blueprint/cmd/ombp@v0.1.0`。这样构建的二进制不会写入 GoReleaser 注入的发布版本，报告的是开发版本 `0.1.0-dev`。

在仓库根目录还可以运行：

```sh
./build/ombp scan . --format json
./build/ombp rules list --format json
./build/ombp rules validate . --format json
./build/ombp check /path/to/project --ci --format json
make check
```

`make check` 依次执行格式检查、`go vet`、带 race 的测试、schema 检查和 `scripts/check_plan.py`。

## 平台支持

严格项目读写在 macOS/Linux 实现；Windows 会明确拒绝，不因交叉编译成功宣称安全文件访问支持。macOS arm64 和 Linux arm64 已实际运行扫描、计划应用和 CI 检查，见[验收记录](docs/implementation/ACCEPTANCE.md)。

## 新工程会生成什么

[空工程的完整 AGENTS.md](docs/examples/empty-project/AGENTS.md) 由 Codex 模板 1.1.1 实际生成。P0 安全与生产授权、P1 Git 授权位于开头，逐条规则的版本、来源和摘要保存在 `.ombp/lock.yaml`。空工程会提示从配置核实命令。

根文件末尾的“项目实战”由项目维护者编辑。例如，团队已安装 `$html-canvas-report` 且已约定产物目录时，可以写入“需要可视化回归报告时，调用 `$html-canvas-report`，保存至 `docs/qa/reports/`”。只记录适用于本工程的约定。手工区首次创建后可修改或删除。对仍锁定旧模板的工程，本版会报告生成器版本漂移。

## 初始化其他工程

将 `ombp` 放到 PATH 后，在目标项目目录运行：

```sh
ombp init
```

默认生成 `AGENTS.md`、`.ombp/profile.json`、`.ombp/project.yaml` 和 `.ombp/lock.yaml`。也可以用 `ombp init /path/to/project` 指定目标目录。只有全部改动都是创建文件时才自动应用，更新已有文件需要审阅计划。

```sh
# 预览不写文件，也不执行被扫描工程中的命令
ombp init /path/to/project --dry-run --print-diff

# 显式保存计划到一个不存在的文件，审阅后再应用
ombp init /path/to/project --plan-out /tmp/ombp-reviewed-plan.json --format json
ombp init /path/to/project --apply --plan /tmp/ombp-reviewed-plan.json --format json
ombp check /path/to/project --ci --format json
```

已有手写 AGENTS.md、人工改过的受管区、override、生效版本变化、过期或伪造计划会被保护/阻断，当前不提供强制覆盖或自动接管。手工区逐字保留，并计入默认 32 KiB 累计指令预算。计划文件路径拒绝敏感目录和用户创建的父级符号链接；macOS 固定系统 `/var`、`/tmp`、`/etc` 别名单独正规化。

## 恢复

真实中断留下日志时，先执行 `ombp recover /path/to/project --format json` 审阅恢复条目；随后用返回的 `journal_sha256` 执行 `ombp recover /path/to/project --apply --journal-sha <sha256> --format json`。恢复不自动触发，活动/未知写入者及冲突人工修改均受到保护。日志为本地恢复数据，其哈希不证明数据来源可信，仍需审阅内容。

如果进程在日志创建前或清除后退出，预览会识别无日志且可确认已退出的写入者，返回 `orphaned_mutex` 与 `mutex_sha256`。用 `recover --apply --mutex-sha <sha256>` 仅移除该写入锁，保留工程文件。摘要绑定到当前项目和锁记录。

## 检查结果与配置

静态 Check 的退出码：

| 退出码 | 含义 |
| --- | --- |
| 0 | 当前静态范围无阻断 |
| 1 | 质量/未知项 |
| 2 | 配置错误 |
| 3 | 检查未完整执行 |
| 4 | 安全/归属/完整性阻断 |

0 不证明工程构建、测试或 Agent 原生加载成功。保存画像标记 `counters_omitted=true`，不把易变遍历计数写入可复现产物；精确计数从本次 scan 报告取得。

`check --format json --output check-report.json` 可在项目根创建报告，已有文件会受到保护。严格 Dry Run 拒绝保存报告或计划。`check` 会定位已移除或迁移的命令声明，并检查实际读取的指令文件里的本地 Markdown 内联链接。

`init --config engineering.yaml` 选择项目内已有的配置。计划绑定该路径和文件摘要，应用时自动使用计划中的配置。后续执行 `check`、`doctor`、`init`、`diff` 时，用 `--config engineering.yaml` 选定它。

## 命令一览

| 命令 | 用途 |
| --- | --- |
| `ombp version` | 显示工具版本 |
| `ombp scan [path]` | 读取声明文件，不执行项目代码 |
| `ombp init [path]` | 初始化项目，创建缺失文件 |
| `ombp diff [path]` | 预览计划中的改动 |
| `ombp check [path]` | 检查已锁定规则和当前静态项目证据 |
| `ombp doctor [path]` | 诊断本地平台和项目配置 |
| `ombp profile [path]` | 读取已保存的项目画像 |
| `ombp recover [path]` | 显式恢复未完成的本地文件事务 |
| `ombp rules list` | 列出内置规则 |
| `ombp rules show <id>` | 显示一条内置规则 |
| `ombp rules validate [path]` | 校验内置规则和项目自定义规则 |

全局参数为 `--format text|json`、`--ci` 和 `--output`。各命令的参数见 `ombp <command> --help`。

## 发布

推送 `v*` 标签会触发 [Go CI and release 工作流](.github/workflows/ci-release.yml)。检查通过后，GoReleaser 发布包含 6 个平台归档和 `checksums.txt` 的 GitHub Release。详见[构建与发布说明](docs/implementation/RELEASE.md)。

## 设计与实施

- [设计文档导航](docs/README.md)
- [实施契约](docs/implementation/CONTRACTS.md)
- [依赖选择与安全 API](docs/implementation/DEPENDENCIES.md)
- [适配器官方依据](docs/implementation/ADAPTER-EVIDENCE.md)
- [当前验收证据与剩余工作](docs/implementation/ACCEPTANCE.md)
- [构建与发布](docs/implementation/RELEASE.md)

AGENTS.md 提供行为指引，硬权限与 CI 门禁仍需工具和平台保障。

## 安全

见 [SECURITY.md](SECURITY.md)。

## 许可证

[MIT](LICENSE) © 2026 bingooyong
