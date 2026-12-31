English | [简体中文](README.zh-CN.md)

# Oh My Blueprint · OMBP

[![Go CI and release](https://github.com/bingooyong/Oh-My-Blueprint/actions/workflows/ci-release.yml/badge.svg?branch=main)](https://github.com/bingooyong/Oh-My-Blueprint/actions/workflows/ci-release.yml)
[![Release](https://img.shields.io/github/v/release/bingooyong/Oh-My-Blueprint)](https://github.com/bingooyong/Oh-My-Blueprint/releases/latest)
[![Go Version](https://img.shields.io/github/go-mod/go-version/bingooyong/Oh-My-Blueprint)](go.mod)
[![License: MIT](https://img.shields.io/github/license/bingooyong/Oh-My-Blueprint)](LICENSE)

**Agent Engineering Blueprint — One Blueprint. Every Agent.**

OMBP (`ombp`) is a local-first tool for initializing AI Agent projects and governing their engineering rules. It builds a traceable profile from the files in a project, matches versioned engineering rules, and generates project instructions (`AGENTS.md` for Codex) together with a lock file that records where each rule came from.

The current release is [`v0.1.0`](https://github.com/bingooyong/Oh-My-Blueprint/releases/tag/v0.1.0). It provides offline scanning, rule resolution and rendering, project initialization, protected plan application, static checks, and explicit recovery. The full MVP, Update/Audit, multi-Agent adapters, Skills, AI features, and enterprise governance are still in progress; see the [Trellis implementation DAG](docs/implementation/task-dag.json). Command help lists only the entry points that actually exist, and unimplemented features do not return placeholder success.

## Features

- **Offline static scan.** `ombp scan` reads a limited set of manifest files. It does not run project scripts, access the network or any model, or read credential contents. Commands it reports are static declarations or candidates, with execution status `NOT_RUN`. Unknown results and results that exceed the scan budget are never upgraded to fully confirmed.
- **Versioned rules.** `ombp rules list`, `ombp rules show <id>`, and `ombp rules validate` inspect the built-in rule set and project custom rules.
- **Project initialization.** `ombp init` creates `AGENTS.md`, `.ombp/profile.json`, `.ombp/project.yaml`, and `.ombp/lock.yaml`. Changes are applied automatically only when every change creates a new file; updating existing files requires a reviewed plan.
- **Preview and plans.** `--dry-run` and `--print-diff` preview changes without writing files. `--plan-out` saves a plan, and `--apply --plan` applies a reviewed plan.
- **Static check.** `ombp check --ci` checks locked rules and current static project evidence.
- **Diagnostics and profile.** `ombp doctor` diagnoses the local platform and project configuration. `ombp profile` reads the stored project profile. `ombp diff` previews planned changes.
- **Explicit recovery.** `ombp recover` inspects and, when authorized, recovers a pending local file transaction or removes an orphaned writer lock.

Only the `codex` adapter is implemented. Passing another value to `--agent` is rejected.

## Installation

### Download a release

Download the archive for your platform from the [latest release](https://github.com/bingooyong/Oh-My-Blueprint/releases/latest), together with `checksums.txt`:

| Platform | Architectures | Archive |
| --- | --- | --- |
| Linux | amd64, arm64 | `ombp_<version>_linux_<arch>.tar.gz` |
| macOS | amd64, arm64 | `ombp_<version>_darwin_<arch>.tar.gz` |
| Windows | amd64, arm64 | `ombp_<version>_windows_<arch>.zip` |

Verify the checksums after downloading the archives and `checksums.txt` into one directory:

```sh
sha256sum -c checksums.txt        # Linux
shasum -a 256 -c checksums.txt    # macOS
```

Extract the archive and put `ombp` (or `ombp.exe`) on your `PATH`. Each archive also contains `LICENSE`. Release binaries report the release version, for example `0.1.0`.

### Build from source

Building requires Go 1.25 or later (the minimum declared in [`go.mod`](go.mod)). The Go module path is `github.com/bingooyong/oh-my-blueprint`.

```sh
git clone https://github.com/bingooyong/Oh-My-Blueprint.git
cd Oh-My-Blueprint
make build
./build/ombp version --format json
```

To install from source into `GOBIN`, run `go install ./cmd/ombp` in the repository, or `go install github.com/bingooyong/oh-my-blueprint/cmd/ombp@v0.1.0`. Binaries built this way do not receive the release version injected by GoReleaser and report the development version `0.1.0-dev`.

From the repository root you can also run:

```sh
./build/ombp scan . --format json
./build/ombp rules list --format json
./build/ombp rules validate . --format json
./build/ombp check /path/to/project --ci --format json
make check
```

`make check` runs formatting, `go vet`, the race-enabled test suite, the schema check, and `scripts/check_plan.py`.

## Platform support

Strict project reads and writes are implemented for macOS and Linux. Windows explicitly refuses them; a successful cross-compile does not mean secure file access is supported on Windows. macOS arm64 and Linux arm64 have run scanning, plan application, and CI checks; see the [acceptance record](docs/implementation/ACCEPTANCE.md).

## What a new project gets

The [complete AGENTS.md of an empty project](docs/examples/empty-project/AGENTS.md) was generated by Codex template 1.1.1. The P0 security and production-authorization rules and the P1 Git-authorization rules come first. The version, source, and digest of each rule are stored in `.ombp/lock.yaml`. An empty project tells you to verify commands from its configuration.

The "项目实战" (project practice) section at the end of the root file is edited by the project maintainers. For example, if the team has installed `$html-canvas-report` and agreed on an output directory, you can write: "When a visual regression report is needed, call `$html-canvas-report` and save it to `docs/qa/reports/`." Record only conventions that apply to this project. The manual section can be edited or deleted after it is first created. For projects still locked to an older template, this version reports generator version drift.

## Initialize another project

With `ombp` on your `PATH`, run this in the target project directory:

```sh
ombp init
```

By default this creates `AGENTS.md`, `.ombp/profile.json`, `.ombp/project.yaml`, and `.ombp/lock.yaml`. Use `ombp init /path/to/project` to choose another target directory. Changes are applied automatically only when every change creates a new file; updating existing files requires a reviewed plan.

```sh
# Preview without writing files or running commands from the scanned project
ombp init /path/to/project --dry-run --print-diff

# Save the plan to a file that does not exist yet, review it, then apply it
ombp init /path/to/project --plan-out /tmp/ombp-reviewed-plan.json --format json
ombp init /path/to/project --apply --plan /tmp/ombp-reviewed-plan.json --format json
ombp check /path/to/project --ci --format json
```

An existing hand-written `AGENTS.md`, a manually edited managed section, overrides, a change in the effective version, and stale or forged plans are protected or blocked. This version does not provide forced overwrite or automatic adoption. The manual section is preserved verbatim and counts toward the default cumulative instruction budget of 32 KiB. Plan file paths reject sensitive directories and user-created parent symbolic links; the fixed macOS system aliases `/var`, `/tmp`, and `/etc` are normalized separately.

## Recovery

If an interrupted run leaves a journal, first run `ombp recover /path/to/project --format json` to review the recovery entries. Then use the returned `journal_sha256` to run `ombp recover /path/to/project --apply --journal-sha <sha256> --format json`. Recovery never starts automatically, and active or unknown writers and conflicting manual edits are protected. The journal is local recovery data; its hash does not prove that the data is trustworthy, so the contents still need review.

If the process exits before the journal is created or after it is cleared, the preview identifies a writer that has no journal and can be confirmed to have exited, and returns `orphaned_mutex` and `mutex_sha256`. Run `recover --apply --mutex-sha <sha256>` to remove only that writer lock and keep the project files. The digest is bound to the current project and lock record.

## Check results and configuration

Static `check` exit codes:

| Code | Meaning |
| --- | --- |
| 0 | No blocking issue in the current static scope |
| 1 | Quality issue or unknown item |
| 2 | Configuration error |
| 3 | Check did not run completely |
| 4 | Security, ownership, or integrity block |

Exit code 0 does not prove that the project builds, that its tests pass, or that an Agent loads the instructions natively. A saved profile is marked `counters_omitted=true` so that volatile traversal counts are not written into reproducible artifacts; exact counts come from the `scan` report of that run.

`check --format json --output check-report.json` creates a report in the project root; an existing file is protected. Strict dry runs refuse to save reports or plans. `check` locates command declarations that were removed or moved, and checks local inline Markdown links in the instruction files it actually reads.

`init --config engineering.yaml` selects an existing configuration inside the project. The plan is bound to that path and the file digest, and applying the plan uses the configuration recorded in it. Later `check`, `doctor`, `init`, and `diff` runs select it with `--config engineering.yaml`.

## Command reference

| Command | Purpose |
| --- | --- |
| `ombp version` | Show the tool version |
| `ombp scan [path]` | Read manifests without executing project code |
| `ombp init [path]` | Initialize the project, creating missing files |
| `ombp diff [path]` | Preview planned changes |
| `ombp check [path]` | Check locked rules and current static project evidence |
| `ombp doctor [path]` | Diagnose the local platform and project configuration |
| `ombp profile [path]` | Read the stored project profile |
| `ombp recover [path]` | Explicitly recover a pending local file transaction |
| `ombp rules list` | List bundled rules |
| `ombp rules show <id>` | Show one bundled rule |
| `ombp rules validate [path]` | Validate built-in and project custom rules |

Global flags are `--format text|json`, `--ci`, and `--output`. Run `ombp <command> --help` for the flags of each command.

## Releases

Pushing a `v*` tag runs the [Go CI and release workflow](.github/workflows/ci-release.yml). After the checks pass, GoReleaser publishes a GitHub Release with the six platform archives and `checksums.txt`. See [Build and release OMBP](docs/implementation/RELEASE.md) for details.

## Design and implementation

- [Design documentation index](docs/README.md)
- [Implementation contracts](docs/implementation/CONTRACTS.md)
- [Dependency choices and safe APIs](docs/implementation/DEPENDENCIES.md)
- [Official sources for adapters](docs/implementation/ADAPTER-EVIDENCE.md)
- [Current acceptance evidence and remaining work](docs/implementation/ACCEPTANCE.md)
- [Build and release](docs/implementation/RELEASE.md)

`AGENTS.md` provides behavioral guidance. Hard permissions and CI gates still need to be enforced by tools and the platform.

## Security

See [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 bingooyong
