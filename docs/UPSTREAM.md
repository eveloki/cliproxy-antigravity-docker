# 上游核对记录

核对日期：2026-09-28。此处是初始源码依据；当前版本以仓库根目录 `upstream-versions.json` 为准。
自动更新会同步版本锁和 Dockerfile，不改写此历史核对记录。

| 组件 | 固定版本 |
| --- | --- |
| CLIProxyAPI | `acdace936fa7df2905500c7f5e0a97d683138dea` |
| cliproxy-antigravity | `89d4a3ded47a375a446eac8739a03f6cbda00755`，源码 pluginVersion `0.1.3` |
| Go builder | `golang:1.26-bookworm`，CPA go.mod 声明 `1.26.0` |
| runtime | `debian:bookworm-slim` |
| agy | 官方 Release `1.2.12`，构建时内置 Linux x64 二进制；SHA256 见版本锁 |

- [CPA Dockerfile](https://github.com/router-for-me/CLIProxyAPI/blob/acdace936fa7df2905500c7f5e0a97d683138dea/Dockerfile)：CGO 开启、Debian 构建与运行。
- [CPA v8 配置](https://github.com/router-for-me/CLIProxyAPI/blob/acdace936fa7df2905500c7f5e0a97d683138dea/config.example.yaml)：server/access/oauth/plugins 字段。
- [插件说明](https://github.com/adeebahmad01/cliproxy-antigravity/blob/89d4a3ded47a375a446eac8739a03f6cbda00755/README.md)：C shared library、provider agy、配置字段、客户端 tool_calls 模拟。
- [插件 ABI smoke](https://github.com/adeebahmad01/cliproxy-antigravity/blob/89d4a3ded47a375a446eac8739a03f6cbda00755/scripts/abi_smoke.py)：构建阶段调用上游自己的 mock 检查。
- [官方安装和认证](https://antigravity.google/docs/cli/install/)：安装器、`~/.local/bin/agy`、安装 flags、SSH 授权码流程。
- [上游用户报告 #854](https://github.com/google-antigravity/antigravity-cli/issues/854)：报告者在强制文件存储环境中成功运行普通 agy 推理，但 daemon 认证失败。

官方安装文档与 issue 是不同证据等级。#854 的单一环境观察不能证明
所有 agy 版本或 Docker 环境均支持稳定文件凭证复用，因此将这项列为实机验收门槛。
本项目没有依赖未经核实的 token 文件格式或自行解析 Google OAuth 文件。

## 固定官方 CLI（2026-09-28）

下载源：https://github.com/google-antigravity/antigravity-cli/releases/tag/1.2.12
资产：`agy_cli_linux_x64.tar.gz`，归档内文件名为 `antigravity`。
SHA256：`26c7c4c661d6c9beda734fcf305031056a6ea46e697c4533e8151179724e2950`。
已下载并核对哈希，本地 `antigravity --version` 返回 `1.2.12`。
CLI 固定版本不参与定时升级；CPA/插件继续解析最新正式 Release 并经测试后发布。

## CLI 更新（2026-10-14）

升级到官方正式版 [1.3.4](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.3.4)。
Linux x64 资产：`agy_cli_linux_x64.tar.gz`。官方 Release 资产 SHA256：
`db5e81e8dee72d282cb1fb5fcd98dc5a43680730d71e3d637a67c874ec077ad3`。
Docker 构建下载后校验该摘要；CI 检查真实 CLI 的无网络、非 root 启动，
并通过 mock 验证 CPA/插件集成。真实 Google 登录与推理仍需部署后验收。
CLI 继续固定版本；本次更新不改变 CPA/插件自动跟踪策略。

新版 CPA 的 Codex 凭据持久化会原子重写 JSON 并使用运行用户所有权和 `0600` 权限。
兼容测试从容器内读取合成凭据，严格比较全部 JSON 字段；旧卷测试继续检查
UID/GID/权限及其他文件的原始字节，仅允许该 Codex JSON 的空白和键顺序变化。

## Upstream refresh (2026-11-17)

- CPA v8.0.75: `c19787b25262b5e6e46a9e8da62f4333e7e478bc`.
- Plugin v0.3.1: `f2b4ac2c5fd5df7b9fe11f32b711715e3d39c60a`.
- Official CLI [1.5.9](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.9),
  Linux x64 SHA256 `8b1f5e56779f2434a0af36f1b715a8392a084de550f8c68bc79821f95fabf3fa`.
  Downloaded archive hash matches the official asset digest; local binary version/help verified.
- CLI [1.4.11 changelog](https://github.com/google-antigravity/antigravity-cli/blob/main/CHANGELOG.md#1411)
  documents `finished_reason`. Upstream plugin v0.3.1 ignores that field; this distribution
  adds the explicit termination guard described in `compat/README.md`.
- Fixed tags, latest/stable promotion checks, historical rc images and Compose volume layout
  remain unchanged. CLI remains manually pinned rather than following unattended updates.

## Release refresh (2026-11-23)

- CPA v8.1.1: `6eb8554f0ede597b2aa3e508ffb3f111d3c2b9e6`.
- Plugin [v0.4.0](https://github.com/adeebahmad01/cliproxy-antigravity/releases/tag/v0.4.0):
  `9054559e99e5a6fd8f834c90480977256816ddd1`.
- Official CLI [1.5.14](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.14),
  Linux x64 asset SHA256 `d58386322d2073e96b33f7cc32b4e9ae2db6228f58440369725967b2de48c7b5`.
  Downloaded bytes match that official digest; local version/help checks passed.
- Replace the source-context unified patch with syntax-based, fail-closed preparation.
  Namespace isolation, early-termination rejection, source version checking and provenance remain.
- v0.4.0 changes managed-account conversation IDs; see both READMEs before resuming old sessions.
- CLI stays manually pinned. Fixed tags remain immutable; latest/stable only advance after testing.
  Historical rc images, Compose paths and volume/seeding behavior are unchanged.

## CLI and plugin routing update (2026-11-25)

- CPA [v8.1.4](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.4) and plugin
  [v0.5.0](https://github.com/adeebahmad01/cliproxy-antigravity/releases/tag/v0.5.0): exact source
  commits are in `upstream-versions.json`.
- Official CLI [1.5.17](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.17),
  Linux x64 archive SHA256 `6304b4f592ae97e59231cfb1b365ee29c155750c9a881f0cc8efe5f5281077cf`.
  Downloaded bytes match the published digest. CLI upgrades remain manual and pinned.
- Plugin [v0.6.0](https://github.com/adeebahmad01/cliproxy-antigravity/releases/tag/v0.6.0)
  replaces self routing with model registration per enabled account. Automatic publishing
  selects stable plugin versions below v0.6.0 pending migration support and continues to
  track CPA stable releases independently.

## Official CLI update (2026-12-15)

- Pin official [1.5.30](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.30),
  Linux x64 SHA256 `716f4af3c71492cb6b42a71bce39cce7f861c301f6919ba5348c295adb036060`.
- The archive digest matched the release. The CLI ran as a non-root user without network
  access and exposed the plugin's expected print, model, effort, and conversation flags.
  This local check did not use Google credentials or execute inference.
