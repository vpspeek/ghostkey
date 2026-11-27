# GhostKey — Keep API Keys, SSH Keys & Git Tokens Out of LLM Context

[English](./README.md) | [简体中文](./README_ZH.md)

[![Platform: Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0a6e5c.svg)](https://ghostkey.link/#download)
[![Protocol: MCP](https://img.shields.io/badge/Protocol-MCP%20(stdio)-0a6e5c.svg)](https://ghostkey.link/en/docs/)
[![Telemetry: Zero](https://img.shields.io/badge/Telemetry-Zero-0a6e5c.svg)](https://ghostkey.link/en/privacy/)
[![Website](https://img.shields.io/badge/Website-ghostkey.link-0a6e5c.svg)](https://ghostkey.link/en/)

**GhostKey** is a local credential vault and MCP execution boundary for Windows. Let **Cursor**, **Claude Code**, **Antigravity**, and any stdio MCP client run real **HTTP API requests**, **SSH commands / file uploads**, **Git operations**, and **remote MCP upstreams** through opaque aliases—while raw tokens, passwords, and private keys stay sealed on your machine.

---

## Architecture

```text
+-----------------------------------+        +------------------------------------------+
| AI / MCP Client                   |        | GhostKey Local Daemon (Windows)          |
| (Cursor / Claude Code /           |  Pipe  |                                          |
|  Antigravity)                     +------->+  1. Verify per-client token & policy     |
|                                   |        |  2. Prompt human approval (when needed)  |
| Sees ONLY aliases:                |        |  3. Unseal secret in memory              |
|  - api_request(service="prod")    |        |     (Credential Manager / DPAPI)         |
|  - server_exec(server="web-01")   |        |  4. Execute HTTPS / SSH / Git / MCP      |
|  - git_exec(repo="app-repo")      |        |  5. Redact secrets before returning      |
+-----------------------------------+        +------------------------------------------+
                                                                  |
                                                                  v
                                                API Origins / SSH Servers / Git Remotes
```

---

## Download (Windows 10 / 11 x64)

- **Windows Installer (6.9 MB)**: https://ghostkey.link/downloads/GhostKey_x64-setup.exe
- **Portable ZIP (9.8 MB)**: https://ghostkey.link/downloads/GhostKey-portable.zip
- **SHA-256 Checksums**: https://ghostkey.link/downloads/SHA256SUMS.txt

Official Site: https://ghostkey.link/en/ · Docs: https://ghostkey.link/en/docs/ · Security Guides: https://ghostkey.link/en/blog/

---

## Plaintext `.env` / `mcp.json` vs. GhostKey

| Risk Vector | Plaintext `.env` / `mcp.json` | GhostKey |
| --- | --- | --- |
| LLM context & prompts | Agents can read tokens from workspace or env | Agents only see aliases (`prod-api`, `web-01`, `app-repo`) |
| Tool stdout & error traces | Raw `Authorization` headers or keys may leak | Known credentials and PEM keys are automatically redacted |
| SSH private keys (`~/.ssh`) | Shell agents can inspect raw key files | Ed25519 keys stay DPAPI-sealed; hosts use pinned fingerprints |
| GitHub PAT / Deploy keys | Broad tokens exposed to shell commands | `git_exec` uses per-repo sealed deploy keys |
| Server `.env` deployments | Model sees secrets when writing config files | `server_put` substitutes `secret_injections` in memory |
| Destructive commands | Unchecked shell execution | Policy gates + 180s auto-deny + Windows Hello / password gate |

---

## Quick MCP Setup

Add a paired client in **Connect** inside GhostKey, then paste the generated snippet into Cursor, Claude Code, or Antigravity:

```json
{
  "mcpServers": {
    "ghostkey": {
      "command": "C:\\Path\\To\\ghostkey-mcp.exe",
      "args": [],
      "env": {
        "GHOSTKEY_CLIENT_NAME": "cursor",
        "GHOSTKEY_TOKEN": "<paired-client-token>"
      }
    }
  }
}
```

Call `list_targets` from your AI client to verify enabled aliases.

---

## Core Tools & Approval Policies

- **`list_targets`** — List enabled HTTP API, SSH, Git, and MCP upstream aliases.
- **`api_request`** — Send HTTP/HTTPS requests with locally injected headers (`GET`/`HEAD` auto-approval optional; writes prompt).
- **`server_exec`** — Run argv commands over SSH with pinned host keys. Modes: **Safe**, **Custom** (exact argv templates), **YOLO** (auto-approves ordinary commands while still prompting on destructive commands), or **Off**.
- **`server_put`** — Upload files (`<= 256 KiB`) with SHA-256 verification and optional **`secret_injections`** so placeholders are replaced with sealed vault secrets right before upload.
- **`git_exec`** — Run `status`, `log`, `diff`, `fetch`, `pull`, `commit`, `push`, and `tag` without handing raw Git credentials to the model.
- **MCP Upstream Relay** — Store remote MCP endpoints & bearer tokens once in GhostKey and relay them via `GHOSTKEY_UPSTREAM`.

All pending approvals fail closed after **180 seconds**. Production / Financial targets can require **Windows Hello** presence verification (automatically falling back to local Windows account password verification when Windows Hello is unavailable).

---

## Editions (100% Offline Verification)

| Feature | Free | Pro (One-Time Purchase) |
| --- | --- | --- |
| HTTP API services | 3 | Unlimited |
| SSH servers | 3 | Unlimited |
| Git repositories | 2 | Unlimited |
| Paired MCP clients | 2 | Unlimited |
| Offline `.lic` verification & zero telemetry | Included | Included |

Get a Pro licence at https://ghostkey.link/en/pricing/ · Privacy Policy: https://ghostkey.link/en/privacy/
