---
layout: article
guide: true
lang: en
locale: en_US
title: Connect Codex CLI to an existing SSH session over MCP
description: Use RSSH to let Codex CLI check a Linux host over an open SSH connection. Review the command, inspect the audit log and revoke access.
image: /og-card.png
seo: {type: Article}
---

# Connect Codex CLI to an existing SSH session over MCP

If your agent can connect to MCP servers on demand, [ask it to use RSSH directly](https://rssh.ofcoder.com/mcp-server.html).
This guide shows how to register the server manually in Codex CLI.

Which Linux build should you test on a remote machine? If you run `uname -m` in
your local terminal, you get your own machine’s architecture. Here you’ll ask
Codex CLI to run that one command in an SSH tab you already have open in RSSH.
You can watch the command run and compare the result with the audit log.

This walkthrough uses [RSSH 1.0.14](https://github.com/rssh-org/rssh/releases/tag/v1.0.14)
on macOS or Linux, a local Bash or Zsh shell, `jq` and a signed-in Codex CLI.
RSSH’s Model Context Protocol (MCP) service runs on your computer. You don’t
need to install an agent on the SSH host or configure a model provider in RSSH.

## 1. Prepare one test connection

1. In RSSH, open **Settings → CLI Tool** and choose **Install CLI** if needed.
   Open a fresh local terminal and check that `rssh mcp --help` works.
2. Under **Settings → AI Diagnose**, turn off **Automatically approve selected tools**.
   This setting applies across conversations.
3. Use one RSSH window with a single SSH connection to a Linux test machine.
   Leave it at an idle POSIX shell prompt. Use a non-sensitive profile name.
   The agent can list terminal names in the window before you grant control.
4. Run `codex mcp list` locally. The example registers a server named
   `rssh_demo`. If you already use that name, choose an unused name throughout.

## 2. Start Codex on your computer

Run this block in your **local** terminal, outside the SSH session. It
captures the connection details from RSSH and passes
the token to Codex through an environment variable in a subshell.

```bash
(
  set +x
  set -e
  connection=$(rssh mcp start) || {
    jq -r '.error.message' <<< "$connection" >&2
    exit 1
  }
  url=$(jq -er '.url' <<< "$connection")
  auth=$(jq -er '.headers.Authorization' <<< "$connection")
  export RSSH_DEMO_TOKEN="${auth#Bearer }"
  codex mcp add rssh_demo --url "$url" --bearer-token-env-var RSSH_DEMO_TOKEN
  codex
)
```

The [Codex MCP configuration](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
stores the server URL and the environment variable name. Keep the connection
JSON out of chat, screenshots and project files. It contains the token for
the local service. To check the service status, open **Settings → AI Diagnose**
and look under **Local agent (MCP)**.

## 3. Review the terminal and the command

Send this prompt in Codex CLI.

> Use only the rssh_demo MCP tools. Call list_sessions. If there isn’t exactly
> one connected SSH terminal, stop. Call open_session for its session_id with
> the title “Check Linux architecture”. After I approve, use run_command to
> run only `uname -m` in that session. Report its output and exit code.

In RSSH, check that the request appears on the intended SSH tab and says
**Check Linux architecture**. Choose **Allow control**. This grants access
to the conversation. A separate command card should appear. Check that the
command is exactly `uname -m`, then select **Run in terminal**. Choose
**Reject** if the target or command differs.

Look for a machine type such as `x86_64` or `aarch64` in the SSH tab.
In the RSSH conversation toolbar, choose **View audit log**. Find the proposed
command and its execution entry. A successful run shows `exit=0`. Expand
**Show output** and compare it with the result Codex reported.

## 4. Revoke access and clean up

1. In the RSSH toolbar, use the plus button labeled **End MCP conversation and
   revoke control**. The SSH tab stays connected. A new conversation needs
   fresh approval.
2. Under **Settings → AI Diagnose → Local agent (MCP)**, select **Stop service**
   to invalidate the window’s token. Do this even if you stopped before approval.
3. Exit Codex CLI. In the local shell, run `codex mcp remove rssh_demo` to
   delete the [server registration](https://learn.chatgpt.com/docs/developer-commands?surface=cli).
   Run `codex mcp list` to confirm it’s gone.

If RSSH reports multiple frontends, check for another RSSH window or a running
JetBrains integration. The [RSSH CLI help](https://github.com/rssh-org/rssh/blob/v1.0.14/cli/src/commands/mcp.rs)
explains how to select a window. If you restart the service, remove the old
registration and repeat step 2 to pick up the new URL and token.

[Watch Codex investigate a login failure with RSSH](/#mcp) · [Download RSSH](/#download) · [RSSH on Glama](https://glama.ai/mcp/servers/rssh-org/rssh)
