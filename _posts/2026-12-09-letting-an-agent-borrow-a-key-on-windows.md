---
layout: post
title: "Letting an agent borrow a key on Windows"
description: "How I gave ChatGPT and Codex access to extra model providers through Windows Credential Manager, and the sandbox boundary that stopped one of them."
date: 2026-12-09 00:00:00 -0500
series: "Notes to my past self"
tags: [tooling, windows, agents]
---

I run two kinds of agent on my Windows machine now. One is the chat in the ChatGPT desktop app. The other is a Codex session: a normal Windows process that happens to think. Both can call a model, and I wanted both to reach models that are not OpenAI's — a DeepSeek endpoint for the cheap, high-volume work, and a Qwen model on a cluster login node for the work that has to stay near the cluster.

The obvious way to do that is to paste the API key into a config file. I tried it. The config file lives in OneDrive, so the key reached three machines and a version history. Agents also read their own configuration and quote it back, so the key turned up in transcripts. Neither is where a secret should live.

What I use instead is one registry and one vault. The registry is a small JSON file: for each endpoint, an alias, a base URL, a model, and the *name* of a credential. The vault is Windows Credential Manager, which holds the keys themselves. The registry carries no secret, so it can be synced and shared. The vault does not need to be.

## Two grants, not one

Access to another model looks like one permission and is really two: knowing where the door is, and holding the key to it. Most setups collapse them into a single file, which is why one leaked file leaks everything.

Splitting them changes what each part is allowed to do. The registry can be copied to a new machine, read by an agent, or pasted into a chat without consequence. The key can be rotated without touching the registry, because the registry only ever names it.

The two also fail differently, and that is the useful part. A wrong URL fails at DNS or TLS, after something has left the machine. A missing credential fails locally, before a request is built. When an agent says it "cannot reach" a provider, that difference tells you which of the two grants is missing.

## The key goes in the vault

Store the key once, by hand. Open **Credential Manager** (Start menu → "Credential Manager") → **Windows Credentials** → **Add a generic credential**, and fill in three fields:

| Field | What I put there |
| --- | --- |
| Internet or network address | `DeepSeek-API-Key` |
| User name | `api-key` |
| Password | the key |

The address is arbitrary. I name entries after the provider or the gateway — `DeepSeek-API-Key`, `Codex-Brine-LLM` — so related entries sort together. The user name is arbitrary too: Credential Manager insists on one, and the key is what the service actually checks, so `api-key` is a placeholder, not a secret. Only the third field needs to be hidden.

The command-line equivalent is shorter and worse:

```powershell
cmdkey /generic:DeepSeek-API-Key /user:api-key /pass:"sk-..."
```

`cmdkey` takes the secret as a command-line argument. It lands in PowerShell's history file and, briefly, in the process list. On a personal machine, for a key I am about to rotate, I will do it. The dialog leaves no such trace, so it is what I use when the key matters.

Either way, confirm the entry exists:

```powershell
cmdkey /list:DeepSeek-API-Key
```

```
Currently stored credentials for DeepSeek-API-Key:

    Target: DeepSeek-API-Key
    Type: Generic 
    User: api-key
```

No password in that output, which is the point: `cmdkey` can tell you an entry exists but cannot hand it back. Reading it needs the credential API. Removing it is one command, and is the whole rotation story from the vault's side:

```powershell
cmdkey /delete:DeepSeek-API-Key
```

## The registry goes in a file

The registry is one JSON object. Mine has three endpoints; two share a credential because they sit behind the same cluster gateway (the cluster host is genericized here):

```json
{
  "providers": {
    "brine-ds": {
      "base_url": "https://llm.example.edu/v1",
      "model": "DeepSeek-V4-Flash-0731",
      "credential_name": "Codex-Brine-LLM"
    },
    "brine-qwen3.8-27B": {
      "base_url": "https://llm.example.edu/v1",
      "model": "Qwen3.8-27B",
      "credential_name": "Codex-Brine-LLM"
    },
    "ds-flash": {
      "base_url": "https://api.deepseek.com",
      "model": "deepseek-flash",
      "credential_name": "ds-sub-agent"
    }
  }
}
```

Four fields per provider, and each does one job:

| Field | What it is | Example |
| --- | --- | --- |
| alias (the key) | the name I say to the agent | `ds-flash` |
| `base_url` | root of an OpenAI-compatible API | `https://api.deepseek.com` |
| `model` | exact model id, as the endpoint expects it | `deepseek-flash` |
| `credential_name` | target name in Credential Manager | `ds-sub-agent` |

I keep the file at `C:\Users\<you>\AppData\Local\LLM\providers.json` (that is, `%LOCALAPPDATA%\LLM`). I should be precise about what that file is, because it looks more official than it is: it is my convention. Nothing in OpenAI's documentation reads `providers.json`, and the desktop app does not treat that path as special. What makes it work is that I tell the agent the path and the schema. A registry nobody reads is just a JSON file.

The aliases matter more than they look. `ds-flash` is what I say to an agent, `ds-sub-agent` is what Windows says, and `sk-...` is what the endpoint checks. Each layer can change without disturbing the others.

## What the agent does with it

At call time the agent resolves one hop at a time: alias → model and URL, `credential_name` → secret. The first two come from the registry, the third from the vault, and the secret goes into an `Authorization` header without touching disk again.

The lookup is a page of PowerShell, most of it a struct definition. I keep it as `Get-LlmKey.ps1`; the agent calls it as a command, so the secret exists only inside the process that builds the request.

```powershell
function Get-LlmKey {
    param([Parameter(Mandatory)][string]$Name)

    if (-not ('LlmCred' -as [type])) {
        Add-Type -TypeDefinition @'
using System;
using System.Runtime.InteropServices;

public static class LlmCred {
    [StructLayout(LayoutKind.Sequential, CharSet = CharSet.Unicode)]
    public struct CREDENTIAL {
        public int Flags, Type;
        public string TargetName, Comment;
        public System.Runtime.InteropServices.ComTypes.FILETIME LastWritten;
        public int CredentialBlobSize;
        public IntPtr CredentialBlob;
        public int Persist, AttributeCount;
        public IntPtr Attributes;
        public string TargetAlias, UserName;
    }

    [DllImport("advapi32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
    public static extern bool CredRead(string target, int type, int flags, out IntPtr credential);

    [DllImport("advapi32.dll")]
    public static extern void CredFree(IntPtr buffer);
}
'@
    }

    $ptr = [IntPtr]::Zero
    if (-not [LlmCred]::CredRead($Name, 1, 0, [ref]$ptr)) {
        throw "No credential named '$Name' (Win32 $([Runtime.InteropServices.Marshal]::GetLastWin32Error()))."
    }
    try {
        $cred = [Runtime.InteropServices.Marshal]::PtrToStructure($ptr, [type][LlmCred+CREDENTIAL])
        [Runtime.InteropServices.Marshal]::PtrToStringUni($cred.CredentialBlob, [int]($cred.CredentialBlobSize / 2))
    }
    finally {
        [LlmCred]::CredFree($ptr)
    }
}
```

Two details are load-bearing. `CredRead` with type `1` reads a generic credential, which is what both `cmdkey /generic` and the dialog's generic-credential form create. And the error code is the Win32 code rather than a vague failure: `1168` means no entry with that name, which is a different problem from `1312` (no credential set for this logon session) or `5` (access denied). Those three codes are the whole diagnosis.

With the lookup working, the request is ordinary. Any OpenAI-compatible endpoint takes the same shape:

```powershell
$key = Get-LlmKey -Name 'DeepSeek-API-Key'
$headers = @{ Authorization = "Bearer $key" }
$body = @{
    model    = 'deepseek-flash'
    messages = @(@{ role = 'user'; content = 'Reply with the word ready.' })
} | ConvertTo-Json -Depth 4

Invoke-RestMethod -Uri 'https://api.deepseek.com/v1/chat/completions' `
    -Method Post -Headers $headers -ContentType 'application/json' -Body $body
```

Note what is absent: the key on a command line. It is read into a variable, used in a header, and gone when the process exits.

Before any of that, check the registry itself. It is the cheapest test and it catches a typo in `credential_name` before an agent does:

```powershell
$path = "$env:LOCALAPPDATA\LLM\providers.json"
$registry = Get-Content $path -Raw | ConvertFrom-Json
$registry.providers.PSObject.Properties | ForEach-Object {
    '{0,-18} {1,-24} {2}' -f $_.Name, $_.Value.model, $_.Value.credential_name
}
```

```
brine-ds           DeepSeek-V4-Flash-0731   Codex-Brine-LLM
brine-qwen3.8-27B  Qwen3.8-27B              Codex-Brine-LLM
ds-flash           deepseek-flash           ds-sub-agent
```

## Where the vault stopped being readable

The registry half worked everywhere. The vault half worked only where the call ran outside a sandbox, and the failure had nothing to do with the JSON.

| Session | Registry | Key | Result |
| --- | --- | --- | --- |
| ChatGPT desktop, chat | readable | denied | found the provider, then refused at the credential |
| Codex on Windows, default sandbox | readable | denied | both keys refused; no HTTP request |
| Codex on Windows, approved retry outside the sandbox | readable | readable | both providers returned HTTP 200 |
| Codex in WSL, calling `powershell.exe` | readable | readable | both returned the expected replies |

I expected the desktop chat to work. Same user, same machine, same file. It found the provider, so the registry grant was fine, and then it failed at the key before sending anything. Codex in its default sandbox failed the same way; with an approved retry outside the sandbox, both providers answered. Codex in WSL, calling Windows PowerShell, also worked.

WSL is the counter-intuitive one. A Windows process started from WSL is still a Windows process, and it gets my normal token, so the keys were there. Being in Linux was never the issue. Being in a sandbox was. I ended up with a table, for the same reason the [statistical-test post](/choosing-a-statistical-test/) is one: the question is which case you are in, not what the theory says.

`CredRead` is explicit about what it reads: "the credential set used is the one associated with the logon session of the current token", and "the token must not have the user's SID disabled" ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-credreadw)). Not the user profile. Not the account. The token and its logon session.

That is why "the same user" is the wrong question. A process can run as me in Task Manager and still hold a different token: a different logon session, a sandbox user, or a restricted token. The Windows sandbox is [documented](https://learn.chatgpt.com/docs/windows/windows-sandbox) to do exactly that. Its `elevated` implementation runs commands as dedicated lower-privilege sandbox users, whose credential set is empty. Its `unelevated` implementation uses "a restricted Windows token derived from your current user" — closer, but still not my token. The desktop app is an [MSIX package](https://learn.chatgpt.com/docs/enterprise/windows-deployment), and the commands it runs go through that sandbox.

I could not see inside the desktop chat's process to say which mechanism applies there, and I am not going to guess in writing. What I can say is that the failure was local and pre-network: the registry read fine, the provider was named, the credential lookup was refused. That is consistent with a sandbox token, and it is not consistent with a bad key.

## When the lookup is denied

First, confirm it is the lookup and not the request. This prints the length, never the value:

```powershell
try {
    $key = Get-LlmKey -Name 'DeepSeek-API-Key'
    "ok: $($key.Length) characters"
} catch {
    "denied: $($_.Exception.Message)"
}
```

If it says `ok`, the vault is fine and the problem is downstream — network, model name, or base URL. If it says `denied`, editing `providers.json` will not help, because the JSON was never the problem.

Then there are three honest options, and I have used two of them:

1. **Run the call outside the sandbox.** In Codex that is the approval prompt that offers to retry with more access. It works, and it is a manual step in every session.
2. **Split the work by capability.** This is what I do now: the chat plans and reviews, and a Codex session does anything that needs a provider key. The agent without vault access delegates to the one with it, instead of being given a copy of the secret.
3. **Broker the key.** A small localhost service running in my session adds the header, and the sandboxed agent calls localhost. The secret never enters the sandbox. I have not built this. It is the option I would take if I needed chat sessions to call providers directly, because the alternative — pasting the key into the chat — is how this post started.

## What I keep

One credential per gateway, shared by every alias behind it, so rotation is scoped: `cmdkey /delete`, then add the new value, and all the aliases that share it pick it up. The registry stays the only thing that knows aliases, so a new machine is one JSON copy plus one key entry per gateway. And the name indirection earns its keep the first time a provider renames a model: the alias the agent uses does not change.

The limits are part of the design, not bugs. Credential Manager is per user and per logon session. It is not a machine-wide secret store, and it is the wrong layer for a service account, a shared build box, or anything that runs as more than one identity. If more than one security context needs the key, you want a real secret manager, not a bigger JSON file.

One thing I did not test: native subagent selection in the app. The successful calls above were direct API calls made by a session, not the app picking a provider from a menu. The distinction is worth keeping in the notes, because those are different features and only one of them is verified here.

The lesson is not that Credential Manager is unreliable. It worked exactly as documented. The lesson is that I had been treating access as a property of my account, when it is a property of the process — and the process is the thing I keep changing. The registry told the agent where the door was. The vault decided whether it was me. In practice, those turned out to be two different questions.
