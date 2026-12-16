---
layout: article
guide: true
lang: zh-Hans
locale: zh_CN
translation: /mcp-server.html
title: 让本地 AI Agent 通过 MCP 使用已有 SSH 会话
description: 安装 RSSH 命令行工具，让本地 AI Agent 在已连接的 SSH 终端检查磁盘空间。了解如何授权、撤销控制、手动配置 MCP 客户端和验证服务端实现。
image: /og-card.png
seo: {type: Article}
---

# 让本地 AI Agent 通过 MCP 使用已有 SSH 会话

## 推荐用法

1. 在 macOS、Windows 或 Linux 的 RSSH 桌面版中，选择**设置 → CLI 工具 → 安装 CLI**。
   内置的 `rssh-cli` 安装后，命令名是 `rssh`。如果已经打开的 Agent 找不到命令，重启 Agent。
2. 在 RSSH 中连接一台 Linux 主机，让终端停在空闲的 Shell 提示符。把下面的 `web-01` 换成实际的终端名称，直接对本地 Agent 说这句话。

   > 用 `rssh` 查一下 `web-01` 的 `/var` 是不是快满了。告诉我还剩多少空间、已用百分之几。只查，不做修改。

3. 在 RSSH 中核对目标标签页，点击**允许控制**。如果出现命令审批卡，检查命令后再执行。
   这个例子只需用 `df -h /var` 查看 `/var` 所在文件系统的空间用量。

这种方式适用于能执行本地命令、按需连接 Streamable HTTP MCP 服务的 Agent。
如果客户端需要预先注册服务，可以参考 [Codex CLI 配置示例](https://rssh.ofcoder.com/codex-ssh-mcp.html)。

## Agent 如何接入已有会话

Agent 先通过 `rssh --help` 找到 `mcp` 子命令，再通过 `rssh mcp --help` 查看启动、连接和工具调用示例。
如果 Agent 没有主动查帮助，可以补一句“先看 `rssh --help` 和 `rssh mcp --help`，按 MCP 示例连接”。

1. **启动服务。** Agent 在本机执行 `rssh mcp start`。[CLI](https://github.com/rssh-org/rssh/blob/main/cli/src/commands/mcp.rs)
   通知正在运行的 RSSH 桌面窗口或本机 JetBrains / Headless 前端启动服务，输出 JSON 后退出。
   若存在多个候选窗口，先核对目标，再用返回的标识执行
   `rssh mcp start --instance <instance_id> --owner <owner_id>`。
2. **建立 MCP 连接。** 客户端使用返回的 `url`（`http://127.0.0.1:<port>/mcp`），
   将 `Authorization` 请求头设为 `headers.Authorization` 的完整值（`Bearer <token>`），
   初始化连接后调用 `tools/list`。不要把令牌贴进对话、截图或项目文件。
3. **选择 SSH 终端。** Agent 调用 `list_sessions` 找到 `web-01`，将该终端的 `session_id` 传给 `open_session`。
   客户端在获得控制权之前就能看到终端名称。如果有多个同名终端，让 Agent 先请你确认目标。

### 工具调用示例

下表列出 MCP 工具的参数。将 `<id>` 替换为 `list_sessions` 返回的终端 ID。

| 工具 | 参数 |
| --- | --- |
| `list_sessions` | `{}` |
| `open_session` | `{"session_id":"<id>","title":"检查 web-01 的磁盘空间"}` |
| `run_command` | `{"session_id":"<id>","cmd":"df -h /var","explain":"查看 /var 所在文件系统的剩余空间","side_effect":"read-only"}` |

`open_session` 会等待你授权，或复用已经授权的对话。命令按当前审批设置执行。
如需逐条确认，在**设置 → AI 排障**中关闭**自动批准已勾选的工具**。此设置对其他对话也生效。

已授权的会话还支持 `load_skill`、`download_file`、`match_file` 和 `patch_file`。
`analyze_locally` 会提示调用方自行分析文件。

## 连接与授权管理

- **手动连接。** 选择**设置 → AI 排障 → 本地 Agent（MCP）→ 启动服务 → 复制连接配置**。
  在客户端选择 Streamable HTTP，按上文填写地址和请求头。
- **更新 CLI。** 如果 `rssh mcp --help` 没有显示示例，在**设置 → CLI 工具**中选择**重新安装 / 更新**，然后打开新的本地终端。
- **撤销授权。** 选择**结束 MCP 对话并收回控制**可以保留 SSH 连接，同时收回该终端的控制权。
  执行 `rssh mcp stop` 或点击**停止服务**可使服务地址和令牌失效。重启后应重新获取连接信息。

## 从源码验证服务端

RSSH 使用 Rust 和 [`rmcp` SDK](https://github.com/rssh-org/rssh/blob/main/app/Cargo.toml) 实现了本地 Model Context Protocol 服务端。
在 [`app/src/mcp.rs`](https://github.com/rssh-org/rssh/blob/main/app/src/mcp.rs) 中，`http::start` 监听本机回环地址上的随机端口，
将 `StreamableHttpService` 挂载到 `/mcp`。`TerminalTools` 实现了 `ServerHandler`，负责处理 `tools/list` 和 `tools/call`。
`tool_definitions` 复用[共享工具定义](https://github.com/rssh-org/rssh/blob/main/core/src/ai/tools.rs)生成 MCP 参数结构。
[会话授权逻辑](https://github.com/rssh-org/rssh/blob/main/core/src/agent.rs)负责将控制权绑定到选定终端。

在 [rssh-org/rssh](https://github.com/rssh-org/rssh) 仓库根目录运行 [HTTP 握手测试](https://github.com/rssh-org/rssh/blob/main/app/src/mcp/tests.rs)。
测试会启动临时服务，发送 `initialize` 并核对 `tools/list` 返回的全部 8 个工具，无需 SSH 账号。

```sh
cargo test -p rssh-app --lib mcp::tests::streamable_http_initializes_and_exposes_supported_tools -- --exact
```
