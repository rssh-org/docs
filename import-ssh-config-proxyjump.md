---
layout: article
guide: true
lang: en
locale: en_US
title: Import an OpenSSH config with ProxyJump into RSSH
description: Convert SSH aliases to RSSH profiles, check the jump host and port in the JSON preview, then import the profiles without copying private keys.
image: /og-card.png
seo: {type: Article}
---

# Import an OpenSSH config with ProxyJump into RSSH

If you reach an application host through a bastion, importing only the
destination address loses part of the route. RSSH stores the destination and
the bastion as two linked profiles. You can check that link in the migration
tool before you change your connection list.

## 1. Try a two-host example

Save this example as `demo.conf` in a temporary folder. Leave your own
`~/.ssh/config` in place. The sample is for preview only and makes no
connection to either host.

```text
Host demo-jump
    HostName jump.example.com
    User relay
    Port 2222

Host demo-app
    HostName app.example.com
    User tester
    Port 22
    ProxyJump demo-jump
```

Open the [RSSH migration tool](https://rssh-org.github.io/migrate/) and switch
to **English** if needed. In the **~/.ssh/config** card, select `demo.conf`.
Leave **Key files (optional)** empty.

## 2. Verify the route before importing

1. Clear the checkbox for `demo-jump`. Keep only `demo-app` selected.
   Its **Bastion** column should still show `demo-jump`.
2. Leave both **Key** selectors on **ssh-agent / default key** and choose
   **Generate rssh JSON**. Expect **2 profiles, 2 credentials**. The tool
   includes the jump host because the selected destination depends on it.
3. Open **Preview JSON**. Find `demo-jump` under `profiles` and note its
   `id`. The `bastion_profile_id` on `demo-app` should match that exact value.
   Check the ports as well. Only the jump host uses `2222`.

Under `credentials`, the two usernames should be `relay` and `tester`.
Each entry should have `"type": "agent"` and `"secret": null`. The two
logins can use different accounts even though the connection crosses both
machines.

## 3. Import your own profiles

1. Make a separate file with the host blocks you want to migrate, including
   the bastion and any defaults they depend on. The converter reads one file.
   If you use `Include`, copy the relevant blocks into that file in order.
2. Load it in the migration tool. Select the destinations and check the
   usernames, ports and bastions. To keep using your SSH agent, leave the key
   file picker empty and choose **ssh-agent / default key** for each profile.
   Keys supplied through the file picker can end up in the downloaded JSON.
3. Generate and preview the file again. Once the route looks right, choose
   **Download rssh-migrate.json**. Keep the file private even when it contains
   only connection details.
4. In [RSSH 1.0.14](https://github.com/rssh-org/rssh/releases/tag/v1.0.14),
   open **Settings → Connection List → Import** and select the downloaded JSON.
   Choose **Edit** on the destination and check **Bastion (jump host)**.
   Then edit the bastion to verify its own address and port.

If an import reports an error, check the connection list before retrying.
Some entries may already have been saved. Reuse the same JSON for a retry
when its contents are correct. Each fresh export from the migration tool
creates new profile IDs and can leave you with duplicate entries.

[Download RSSH](/#download) · [Use an existing SSH session with Codex CLI](codex-ssh-mcp.html)
