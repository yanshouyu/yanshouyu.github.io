---
layout: post
title: "Letting an agent borrow a key on Windows"
description: "How I let one agent access another agent's entry with Windows Credential Manager and a small registry, and which sessions can actually spend the key."
date: 2026-12-09 00:00:00 -0500
series: "Notes to my past self"
tags: [tooling, windows, agents]
---

Agents are easy to run and awkward to connect. I have a model endpoint I want a second agent to use: not the agent I am talking to, but a session it can hand work to. The requirement is one line — let an agent access another agent's entry, a model endpoint registered under a name, without the key passing through the prompt, a config file in OneDrive, or a chat transcript.

The design is two pieces. The key lives in Windows Credential Manager. A small registry file says which endpoint uses which credential. The registry is knowing where the door is; the credential is holding the key to it.

That split is not decoration. The registry contains no secret, so it can be synced, copied to another machine, or read by any agent. The credential does not move, so rotating the key does not touch the registry — the registry only ever names it.

## Store the key

Open **Credential Manager** → **Windows Credentials** → **Add a generic credential**, and fill in three fields:

| Field | Value |
| --- | --- |
| Internet or network address | `DeepSeek-API-Key` |
| User name | `api-key` |
| Password | the key |

Only the third field is secret. The address and the user name are labels; I pick them so the entry sorts and reads clearly.

The command-line equivalent is:

```powershell
# powershell
cmdkey /generic:DeepSeek-API-Key /user:api-key /pass:"sk-..."
```

To confirm the entry:

```powershell
# powershell
cmdkey /list:DeepSeek-API-Key
```

## Get the API Key for WSL

Since WSL can run powershell commands, we can get the API key in WSL:

```bash
export DS_API_KEY=$(powershell.exe -NoProfile -Command '(Get-StoredCredential -Target "DeepSeek-API-Key").GetNetworkCredential().Password' | tr -d '\r')
```

Make sure to trim the Windows CRLF line endings.

## Register the entry for other agents

One entry is enough to show the shape:

```json
{
  "providers": {
    "ds-flash": {
      "base_url": "https://api.deepseek.com",
      "model": "deepseek-flash",
      "credential_name": "DeepSeek-API-Key"
    }
  }
}
```

`ds-flash` is the alias I give the agent. `base_url` and `model` are the endpoint. `credential_name` is the target from the previous step — a name, not a key. I keep the file at `%LOCALAPPDATA%\LLM\providers.json`; any path works as long as the agent is told where it is. Nothing in OpenAI's documentation requires that file — it is my convention, and the agent reads it because I say so.

## What works, and what does not

The registry half travels. The credential half does not.

| Where the agent runs | Registry | Key |
| --- | --- | --- |
| ChatGPT desktop, chat | yes | no |
| Codex on Windows, default sandbox | yes | no |
| Codex on Windows, after an approved retry outside the sandbox | yes | yes |
| Codex in WSL, calling Windows PowerShell | yes | yes |

Credential Manager returns the credential set for the logon session of the calling token. A sandbox can change that token — a dedicated sandbox user, or a restricted token derived from mine — and the set that comes back is empty or unavailable. WSL is not the problem: the process it starts is still a normal Windows process with my token.

The table is the same device as [the statistical-test post](/choosing-a-statistical-test/): list the cases, then read the row you are in. That leaves one rule. An agent that can read the file may still be unable to spend the key, and the file will never tell you which. Test the pair, not the registry.

## What I keep

The registry is the shareable half; the vault is the half that stays on one machine. The agent gets the address, the OS decides whether it gets the key, and rotation happens in one place. For one user on one machine that is enough, and it is the smallest version of the idea I have found.
