---
layout: article
guide: true
lang: en
locale: en_US
translation: /mcp-server-zh.html
title: Use an AI agent with an open SSH session over MCP
description: Install the RSSH CLI, ask a local agent to check disk space over SSH and approve the session in RSSH. Includes Streamable HTTP setup, tools and a Rust server test.
image: /og-card.png
seo: {type: Article}
---

# Use an AI agent with an open SSH session over MCP

## Start with a question

1. In RSSH on macOS, Windows or Linux, choose **Settings → CLI Tool → Install CLI**.
   This installs the bundled `rssh-cli` as `rssh`. Restart your agent if it was already running and cannot find the command.
2. Open an SSH connection to a Linux host in RSSH. Leave the shell at an idle prompt.
   In your local agent, replace `web-01` with the name of the connected terminal and ask a question.

   > Use `rssh` to check whether `/var` is almost full on `web-01`. Report the available space and percentage used. Make no changes.

3. In RSSH, verify the target tab and choose **Allow control**. If a command card appears,
   review the command before approving it. For this example, `df -h /var` reports space on the filesystem containing `/var`.

This workflow requires an agent that can run local commands and connect to a Streamable HTTP MCP server on demand.
If your client requires advance registration, use the [Codex CLI setup example](https://rssh.ofcoder.com/codex-ssh-mcp.html).

## How the agent connects

The agent runs `rssh --help` to discover the `mcp` subcommand, then `rssh mcp --help` for connection and tool examples.
If it needs a hint, tell it “Read `rssh --help` and `rssh mcp --help`, then follow the MCP example to connect.”

1. **Start the server.** The agent runs `rssh mcp start` on your computer. The [CLI](https://github.com/rssh-org/rssh/blob/main/cli/src/commands/mcp.rs)
   asks a running RSSH desktop window or local JetBrains/headless frontend to start its server. The CLI prints JSON and exits.
   If several frontends match, identify the intended window before retrying with
   `rssh mcp start --instance <instance_id> --owner <owner_id>` from the returned candidates.
2. **Connect over MCP.** The client uses the returned `url` (`http://127.0.0.1:<port>/mcp`) and the full
   `headers.Authorization` value (`Bearer <token>`) as the `Authorization` header. It initializes the MCP connection and calls `tools/list`.
   Keep the token out of chat, screenshots and project files.
3. **Select the SSH terminal.** The agent calls `list_sessions`, finds `web-01` and passes its `session_id` to
   `open_session`. The client can see terminal names before you grant control. If the target is ambiguous, have the agent ask you to choose.

### Example tool calls

These are MCP tool arguments. Replace `<id>` with the terminal ID from `list_sessions`.

| Tool | Arguments |
| --- | --- |
| `list_sessions` | `{}` |
| `open_session` | `{"session_id":"<id>","title":"Check disk space on web-01"}` |
| `run_command` | `{"session_id":"<id>","cmd":"df -h /var","explain":"Check free space on the filesystem containing /var","side_effect":"read-only"}` |

`open_session` waits for your approval or reuses an accepted conversation. Commands follow your approval settings.
To review each command, turn off **Automatically approve selected tools** under **Settings → AI Diagnose**.
This setting applies across conversations.

An accepted session also supports `load_skill`, `download_file`, `match_file` and `patch_file`.
`analyze_locally` tells the calling agent to analyze the file itself.

## Manage access

- **Connect manually.** Open **Settings → AI Diagnose → Local agent (MCP) → Start service → Copy connection details**.
  Select Streamable HTTP in your client and use the URL and header described above.
- **Check the CLI.** If `rssh mcp --help` lacks examples, select **Settings → CLI Tool → Reinstall / Update** and open a new local terminal.
- **Revoke access.** Choose **End MCP conversation and revoke control** in RSSH to release the terminal while keeping SSH connected.
  Run `rssh mcp stop` or choose **Stop service** to invalidate the endpoint and token. Get fresh connection details after restarting.

## Verify the server from source

RSSH implements a local Model Context Protocol server in Rust with the [`rmcp` SDK](https://github.com/rssh-org/rssh/blob/main/app/Cargo.toml).
In [`app/src/mcp.rs`](https://github.com/rssh-org/rssh/blob/main/app/src/mcp.rs), `http::start` binds a random loopback port and mounts `StreamableHttpService` at `/mcp`.
`TerminalTools` implements `ServerHandler` for `tools/list` and `tools/call`. Its `tool_definitions` function builds the MCP schemas from the
[shared tools](https://github.com/rssh-org/rssh/blob/main/core/src/ai/tools.rs). [Session authorization](https://github.com/rssh-org/rssh/blob/main/core/src/agent.rs) ties control to the selected terminal.

From the root of [rssh-org/rssh](https://github.com/rssh-org/rssh), run the [HTTP handshake test](https://github.com/rssh-org/rssh/blob/main/app/src/mcp/tests.rs).
It starts a temporary server, sends `initialize` and checks all eight tools returned by `tools/list`. No SSH account is required.

```sh
cargo test -p rssh-app --lib mcp::tests::streamable_http_initializes_and_exposes_supported_tools -- --exact
```
