<p align="center"><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>简体中文</b></p>

<div align="center">
  <h1>cliproxyapi-plugin-usage-audit</h1>
  <p>面向 CLIProxyAPI 的原生 Go 插件：审计 Token 用量、聚合请求日志，并提供支持英语/韩语/简体中文的响应式 Web 仪表盘。</p>

  <p>
    <a href="https://go.dev" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/Go-1.26.9-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go 1.26.9" /></a>
    <a href="https://react.dev" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" /></a>
    <a href="https://github.com/dohwi/cliproxyapi-plugin-usage-audit/actions/workflows/verify.yml" target="_blank" rel="noreferrer"><img src="https://img.shields.io/github/actions/workflow/status/dohwi/cliproxyapi-plugin-usage-audit/verify.yml?branch=main&style=flat-square&label=verify" alt="验证工作流状态" /></a>
    <a href="LICENSE" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="MIT License" /></a>
  </p>

  <p><a href="#preview">Preview</a> · <a href="#features">Features</a> · <a href="#getting-started">Getting Started</a> · <a href="#routes">Routes</a> · <a href="#language">Language</a> · <a href="#operations--tooling">Operations</a></p>
</div>

---

## Overview

`cliproxyapi-plugin-usage-audit` 是一款由 CLIProxyAPI 宿主直接加载的 `c-shared` C ABI 原生 Go 插件。它通过异步环形缓冲区，无损捕获并持久化经代理的每一次 LLM 请求的 Token 用量（输入、缓存、推理、输出与合计）、延迟、状态码以及按提供商/模型划分的统计，并在嵌入式响应式仪表盘中可视化展示。

## Preview

| 桌面仪表盘 | 移动端 |
| :---: | :---: |
| <img src="docs/assets/usage-desktop.en.png" alt="Token 用量仪表盘：周期筛选、输入/输出汇总、图表与请求日志" width="100%" /> | <img src="docs/assets/usage-mobile.en.png" alt="移动端 Token 用量仪表盘" width="100%" /> |

## Features

- **异步无损采集**：非阻塞环形缓冲队列与后台 worker，在不增加代理请求延迟的前提下持久化用量日志。
- **多维度 Token 聚合**：按提供商、端点、模型与状态（成功/失败）实时汇总，并提供按日的请求数与 Token 消耗统计。
- **游标式请求日志**：反向游标分页，配合高性能 Top-K 选择算法。
- **现代响应式仪表盘**：基于 React 19 与 Radix UI 的日期范围选择器、筛选与响应式表格布局。
- **多语言界面**：支持英语、韩语与简体中文；默认跟随 CLIProxyAPI 控制台语言，可在仪表盘顶栏的语言菜单中切换（见[语言](#language)）。
- **稳健的存储**：损坏行隔离、原子快照解码与安全轮转。
- **脱敏工具**：独立 CLI，以非破坏性方式审计并清理 API 密钥、提示词正文等敏感数据。

## Tech Stack

| 领域 | 技术 / 规范 |
|---|---|
| 运行时与 ABI | Go 1.26.9、cgo、C 共享库（`.so` / `.dylib` / `.dll`） |
| 宿主集成 | CLIProxyAPI 插件 C ABI（依赖 `v8.0.72` SDK） |
| 嵌入式 UI | React 19、Radix UI 原语、esbuild 打包 |
| 持久化 | 轮转 JSONL 日志、内存快照缓存 |
| 内置字体 | SUIT Regular/SemiBold、Manrope Variable（自托管 WOFF2） |
| 验证 | Go race/vet、Node 契约/i18n/认证门测试，各平台原生 C 冒烟测试（`dlopen` / `LoadLibrary`） |

## Getting Started

插件为 CGO `c-shared` 库，请在目标平台（Linux、macOS 或 Windows；amd64 或 arm64）上使用 C 编译器（gcc 或 clang）本地构建。

使用 [mise](https://mise.jdx.dev) 引导本地运行时：

```bash
# 托管的运行时
mise trust
mise install

# 原生构建工具：Ubuntu/Debian
sudo apt-get update && sudo apt-get install -y build-essential
# macOS: xcode-select --install      Windows: mingw-w64 gcc（x64 用 MSYS2 UCRT64，arm64 用 CLANGARM64）与 Git Bash

# 运行测试与原生 ABI 冒烟测试（无 make 时也可直接用脚本）
make verify
scripts/build-native.sh
```

### Build

```bash
make build
```

构建产物为 `artifacts/usage-audit.so`（macOS 为 `.dylib`，Windows 为 `.dll`）及对应头文件。

### Rebuilding the dashboard UI

常规 Go 构建不需要前端工具链，因为生成的仪表盘已纳入版本库。修改 `ui/entry.tsx` 或 vendored 组件后请重新生成：

```bash
cd ui
npm ci
npm run build
```

这会重写 `internal/plugin/dashboard.html` 中的标记区域，请勿手动编辑这些生成区域。详见 [ui/README.md](ui/README.md)。

## Install

在 [CLIProxyAPI Plugins Store](https://github.com/router-for-me/CLIProxyAPI-Plugins-Store) 上架后，可从宿主插件页安装 `usage-audit`。手动安装时，从[最新发布](https://github.com/dohwi/cliproxyapi-plugin-usage-audit/releases/latest)下载 `usage-audit_<version>_<os>_<arch>.zip` 与 `checksums.txt`，用 `sha256sum -c checksums.txt` 校验（macOS 使用 `shasum -a 256 -c`），再将库解压到宿主插件目录。

每次发布均包含商店要求的全部六个平台；Release 工作流仅在六者均构建通过且通过原生冒烟测试后才会发布：

| 平台 | 资源包 | 库文件 |
|---|---|---|
| Linux x64 | `usage-audit_<version>_linux_amd64.zip` | `usage-audit.so` |
| Linux arm64 | `usage-audit_<version>_linux_arm64.zip` | `usage-audit.so` |
| macOS Intel | `usage-audit_<version>_darwin_amd64.zip` | `usage-audit.dylib` |
| macOS Apple 芯片 | `usage-audit_<version>_darwin_arm64.zip` | `usage-audit.dylib` |
| Windows x64 | `usage-audit_<version>_windows_amd64.zip` | `usage-audit.dll` |
| Windows arm64 | `usage-audit_<version>_windows_arm64.zip` | `usage-audit.dll` |

Linux 构建需要 glibc 2.36 或更低版本（官方 Debian bookworm 镜像）。

### Data directory

用量记录保存在 `usage.jsonl`（轮转后为 `.1`、`.2`、…），目录按以下顺序解析：宿主进程的 `USAGE_AUDIT_DATA_DIR` 环境变量 → 宿主 `config.yaml` 中 `plugins.configs.usage-audit` 下的 `data_dir` → 每用户默认路径 `<user-config-dir>/cliproxyapi/usage-audit`（Linux：`~/.config/cliproxyapi/usage-audit`，macOS：`~/Library/Application Support/cliproxyapi/usage-audit`，Windows：`%AppData%\cliproxyapi\usage-audit`）。**无需额外配置**：默认路径即可使用；在同一插件配置中设置 `strict_decoding: true` 可启用严格记录解码。若均不可用，插件在无存储的情况下运行并记录日志。较早版本默认使用固定路径 `/var/lib/homelab/...`；若要沿用已有目录，请设置 `USAGE_AUDIT_DATA_DIR`。

每条记录仅包含 Token 数量、耗时、提供商/模型名称及稳定的凭据索引，不会存储客户端 API 密钥、宿主的用量 `source`（可能是上游 API 密钥或账户邮箱）、提示词或响应。自 0.6.2 起，打开日志时还会清除旧版本写入的 `api_key_id` 与 `source` 字段。

### Releasing

将 `internal/plugin/plugin.go` 中的 `pluginVersion` 递增并推送到 `main` 即可。Release 工作流会读取版本号；若 `vX.Y.Z` 已存在则跳过，否则先跑测试，再在各平台原生 runner 上构建，打包为 `<id>_<version>_<os>_<arch>.zip`，生成 `checksums.txt` 并创建标签与 GitHub Release。CLIProxyAPI 插件商店读取最新发布，插件页随即显示更新。

也可手动推送匹配的 `vX.Y.Z` 标签或手动触发工作流。版本须为点分数字形式（`vX.Y.Z`）且与 `pluginVersion` 一致；仅当六个平台全部构建并通过原生冒烟测试后才会发布。

## Language

仪表盘提供英语、韩语与简体中文（`zh-CN`）。顶栏（及管理密钥界面）的翻译图标可打开语言菜单：**跟随 CLIProxyAPI**（默认，旁显示当前控制台语言），以及 English、한국어、简体中文。

- **跟随控制台**：选择「跟随 CLIProxyAPI」时，页面使用控制台语言，控制台切换时界面同步更新：韩语 → 韩语；任意中文（`zh-CN`，以及因无繁体翻译而以简体显示的 `zh-TW`/`zh-HK`）→ 简体中文；其他语言 → 英语。在控制台外时以同样规则使用浏览器语言，否则回退为英语。
- **固定语言**：在菜单中选择某一语言后，将不受控制台语言影响，直至再次选择「跟随 CLIProxyAPI」。
- **共享设置**：选择保存在浏览器键 `cpa_plugin_language`（`auto`、`en`、`ko` 或 `zh-CN`）下，与其他 dohwi CLIProxyAPI 插件页共用；在同一源下修改一处会同步到其他已打开页面。旧版键（`cpa_plugin_lang`、`cpa_plugin_lang_host`）已弃用，各页默认从「跟随 CLIProxyAPI」开始。
- **隐私**：页面仅将语言与主题模式（系统/浅色/深色）写入 `localStorage`。管理密钥仅保存在当前标签的 `sessionStorage` 中，不会写入 `localStorage`、Cookie 或 URL。为便利起见，可能只读使用宿主管理中心在同源下已保存的密钥、主题与语言（当宿主「记住密码」关闭或保存地址为其他源时不使用）。
- **未翻译项**：宿主显示的插件名称与侧边栏提示在加载时注册一次，名称固定为商店名「Usage Audit」，提示为双语（「Token usage and request log dashboard · 토큰 사용량·요청 로그 대시보드」）。
- **错误信息**：API 错误保留英文 `error` 文案并附带稳定 `code`；仪表盘以所选语言显示已知代码。

## Routes

CLIProxyAPI 宿主加载插件后，可使用以下路由。仅静态外壳无需认证；所有用量数据均需管理密钥：

| Method | Route | 说明 |
|---|---|---|
| `GET` | `/v0/resource/plugins/usage-audit/dashboard` | 响应式用量审计仪表盘（静态外壳，无数据） |
| `GET` | `/v0/management/plugins/usage-audit/data/summary` | 按周期与筛选条件的聚合摘要（仪表盘） |
| `GET` | `/v0/management/plugins/usage-audit/data/records` | 基于游标的请求日志（仪表盘） |
| `GET` | `/v0/management/plugins/usage-audit/dashboard` | 管理路径下的仪表盘 |
| `GET` | `/v0/management/plugins/usage-audit/summary` | 聚合摘要（管理 API） |
| `GET` | `/v0/management/plugins/usage-audit/records` | 请求日志（管理 API） |
| `DELETE` | `/v0/management/plugins/usage-audit/records` | 清除已存储记录 |

## Operations & Tooling

提供在不原地修改文件的前提下，审计或脱敏日志中敏感信息的工具：

```bash
# 对示例数据做脱敏试运行审计
make audit-dry-run

# 审计运营日志（只读）
make audit-dry-run USAGE_LOG_PATH=/path/to/usage.jsonl

# 基于服务停止边界的安全脱敏试运行
make boundary-sanitize-dry-run USAGE_LOG_PATH=/path/to/usage.jsonl
```

完整流程见[脱敏运行手册](docs/sanitization-runbook.md)。

## Project Structure

```text
cliproxyapi-plugin-usage-audit/
├── main.go                     # c-shared C ABI 入口（usage.handle、管理路由）
├── cmd/
│   └── usage-audit-sanitize/   # 独立日志审计与脱敏 CLI
├── internal/
│   ├── plugin/                 # 插件生命周期、仪表盘服务、Top-K 查询
│   │                           #   dashboard.html（生成的 UI 区域）、style.css、app.js
│   ├── queue/                  # 非阻塞环形缓冲队列
│   └── store/                  # JSONL 文件存储、轮转、快照解码
├── ui/                         # React 仪表盘源码与构建流水线
├── docs/                       # 仪表盘设计、结构加固、脱敏手册
├── scripts/                    # 发布打包、原生构建、审计/脱敏脚本与 UI 回归测试
├── testdata/                   # 合成用量示例数据
├── verification/               # 跨平台原生 C ABI 冒烟测试（dlopen / LoadLibrary）
├── Makefile                    # 构建、验证与冒烟测试目标
└── THIRD_PARTY_NOTICES.md      # SDK 与内置字体许可声明
```

## Documentation

- [Dashboard Design](docs/dashboard-design.md)：仪表盘 UI/UX 架构与状态流
- [Structural Hardening](docs/structural-hardening.md)：存储故障隔离与队列恢复指南
- [Sanitization Runbook](docs/sanitization-runbook.md)：运营日志脱敏流程

## License

[MIT](LICENSE)。在保留版权与许可声明的前提下，可自由使用、修改、分发及商业使用。

本插件依赖的 CLIProxyAPI SDK 为独立项目，适用其自有许可证；见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## Security & Attribution

- 真实的用量日志、账户密钥与提示词正文不会提交到本仓库。
- CLIProxyAPI SDK 与内置字体许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。