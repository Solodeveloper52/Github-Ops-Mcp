<div align="center">
  <img src="banner.png" alt="GitHub Ops MCP" width="100%">
</div>

<div align="center">

[![Release](https://img.shields.io/github/v/release/Solodeveloper52/Github-Ops-Mcp?style=flat-square&logo=github)](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![MCP Compatible](https://img.shields.io/badge/MCP-compatible-blueviolet?style=flat-square)](https://modelcontextprotocol.io)

**Talk to your GitHub organisation — in plain English.**

</div>

---

GitHub Ops MCP is a self-contained binary that connects your AI assistant (GitHub Copilot, Claude, Cursor, Windsurf) directly to your GitHub organisation via the [Model Context Protocol](https://modelcontextprotocol.io). No Python, no scripts, no clicking.

Ask your AI to:

- "Archive all repos with no activity in the last 6 months — show me a preview first"
- "Transfer `payments-service` from `old-org` to `new-org` — run the safety check first"
- "Which outside collaborators have write access to our private repos?"
- "Rotate the `DEPLOY_KEY` Actions secret across every repo in my-org"

Every mutation defaults to **dry-run preview** — you see exactly what will change before anything touches the API.

---

## Install

### Linux / macOS

```bash
curl -fsSL https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-linux-x64 \
  -o github-ops-mcp && chmod +x github-ops-mcp && sudo mv github-ops-mcp /usr/local/bin/
```

> macOS: replace `linux-x64` with `macos-arm64`

### Windows (PowerShell)

```powershell
irm https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-windows-x64.exe `
  -OutFile "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\github-ops-mcp.exe"
```

Or use the one-line install script:

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/Solodeveloper52/Github-Ops-Mcp/main/install.sh | bash
```

```powershell
# Windows
irm https://raw.githubusercontent.com/Solodeveloper52/Github-Ops-Mcp/main/install.ps1 | iex
```

---

## Quick start

```bash
# 1. Set your GitHub token (PAT with org read/write permissions)
export GITHUB_TOKEN=ghp_your_token_here

# 2. Start the server
github-ops-mcp
```

The server listens on **stdio** by default (perfect for AI clients). For browser-based debugging, use HTTP mode:

```bash
MCP_TRANSPORT=http MCP_PORT=8000 github-ops-mcp
# Health check: http://localhost:8000/health
```

---

## Connect to your AI client

### VS Code Copilot Chat

Create or update `.vscode/mcp.json` in your project (or `%APPDATA%\Code\User\mcp.json` globally):

```json
{
  "servers": {
    "github-ops": {
      "type": "stdio",
      "command": "github-ops-mcp",
      "env": {
        "GITHUB_TOKEN": "${env:GITHUB_TOKEN}"
      }
    }
  }
}
```

Then open **Copilot Chat** (`Ctrl+Alt+I`) and switch to **Agent mode**. You will see GitHub Ops tools available.

### Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or
`%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "github-ops": {
      "command": "github-ops-mcp",
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

### Cursor

`.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "github-ops": {
      "command": "github-ops-mcp",
      "env": {
        "GITHUB_TOKEN": "${env:GITHUB_TOKEN}"
      }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "github-ops": {
      "command": "github-ops-mcp",
      "env": {
        "GITHUB_TOKEN": "${env:GITHUB_TOKEN}"
      }
    }
  }
}
```

---

## What can it do?

140+ tools across 33 domains:

| Domain | What you can ask |
|---|---|
| **Repositories** | List, archive, rename, delete, bulk-change visibility, topics |
| **Teams & Users** | Create teams, invite members, change roles, remove access |
| **Actions** | Trigger workflows, list runs, rerun jobs, manage secrets |
| **Security** | Secret scanning, code scanning, Dependabot alerts, GHAS |
| **Pull Requests** | List, create, merge, request reviews, dismiss stale reviews |
| **Issues** | Create, update, close, comment, label, assign |
| **Branch Protection** | Get, set, and delete protection rules |
| **Rulesets** | Create and manage advanced org/repo rulesets |
| **Environments** | Manage deployment environments, protection rules, secrets |
| **Migration** | Transfer repos between orgs with pre-flight safety checks |
| **Packages** | List packages, delete/restore versions (containers, npm, Maven) |
| **Audit Log** | Query org audit events by actor, date, or event type |
| **Copilot** | Seat assignment, usage reporting |
| **+ 20 more** | Deploy keys, webhooks, releases, projects, discussions, checks... |

---

## Safety-first design

| Feature | How it works |
|---|---|
| **Dry-run by default** | Every mutation tool previews its planned changes. Nothing is written until you confirm with `dry_run=False` |
| **Read-only mode** | Set `READ_ONLY=true` to block all mutations server-wide |
| **Pre-transfer checks** | `pre_transfer_check` surfaces blockers, warnings, and infos before a repo transfer executes |
| **Audit trail** | Every tool call is recorded to a local SQLite DB — query via `github-ops://audit/runs` |
| **Toolset filtering** | `ENABLED_TOOLSETS=repos,teams` — mount only the domains you need |
| **Tool blocking** | `EXCLUDE_TOOLS=delete_repository,delete_team` — permanently disable specific tools |
| **Input sanitisation** | All inputs stripped of BiDi controls, Unicode tag blocks, and hidden characters |
| **Encrypted secrets** | Secret values are NaCl sealed-box encrypted locally — plaintext never leaves the process |

---

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `GITHUB_TOKEN` | *(required)* | PAT or GitHub App token. Needs `repo`, `admin:org` scopes for full access. |
| `GITHUB_HOST` | `api.github.com` | Override for GitHub Enterprise Server (`ghes.yourcompany.com`) |
| `MCP_TRANSPORT` | `stdio` | `stdio` (default) or `http` |
| `MCP_PORT` | `8000` | Bind port when using HTTP transport |
| `MCP_HOST` | `127.0.0.1` | Bind address when using HTTP transport |
| `READ_ONLY` | `false` | `true` to block all mutations server-wide |
| `ENABLED_TOOLSETS` | *(all defaults)* | Comma-separated list of toolset IDs to mount |
| `EXCLUDE_TOOLS` | `""` | Comma-separated tool names to permanently disable |
| `ENABLED_FEATURES` | `""` | Feature flags: `insiders`, `audit_logging`, `bulk_graphql` |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, or `ERROR` |

---

## Pro tip: write a custom skill for dramatically better results

Out of the box the AI knows *how* to use GitHub Ops tools, but it does not know *your* org — your naming patterns, your team structure, your critical repos, or your branching strategy.

A short custom instructions file teaches the AI your context. This unlocks much sharper suggestions and lets you add your own guardrails on top of the built-in safety defaults.

### VS Code Copilot Chat

For Example Add `.github/copilot-instructions.md` to any repo to give Copilot your org context:

```markdown
## My Org — GitHub Ops guidelines

### Our org
- GitHub org slug: `my-company`
- Production repos are prefixed with `prod-`
- All repos must be private — never change visibility to public
- Default branch is always `main`

### Team ownership
- Backend: team `backend-eng` — owns all `svc-*` repos
- Platform: team `platform` — owns infra and tooling repos

### Guardrails (always follow these)
- ALWAYS run `pre_transfer_check` before any repo transfer
- ALWAYS show a dry_run preview before bulk operations
- NEVER delete a repository — archive instead
- NEVER remove the last admin from a team

### Preferred workflows
- Stale repos (no pushes in 6 months) → archive, do not delete
- New service repo → private, add to `backend-eng` team, add topics: `service`, `<language>`
```

### Claude Desktop — custom system prompt

In **Settings → Custom Instructions** add:

```
When using GitHub Ops tools:
- My org is "my-company"
- Always preview with dry_run=True before applying changes
- Never make repos public
- Assign new repos to the "platform" team by default
```

### Cursor — .cursorrules

Add a `.cursorrules` file at your project root:

```
GitHub Ops MCP is connected. My GitHub org is "my-company".
Always run pre_transfer_check before transferring repositories.
Always confirm dry_run preview before executing bulk mutations.
Never delete repos — archive instead.
```

### Why this matters

| Without custom instructions | With custom instructions |
|---|---|
| "Which org should I use?" asked every time | Knows your org slug automatically |
| Generic suggestions | Follows your exact naming conventions |
| No org-specific guardrails | Enforces your policies on top of built-in safety gates |
| Generic team assignments | Routes new repos to the right team automatically |

The more context you provide, the more the AI behaves like a team member who already knows your setup.

---

## Token scopes

| Use case | Required scopes |
|---|---|
| Read-only org exploration | `read:org`, `repo` (read) |
| Repo management | `repo`, `delete_repo` |
| Team and member management | `admin:org` |
| Actions and secrets | `repo`, `workflow` |
| Org audit log | `read:audit_log` |
| Copilot seat management | `manage_billing:copilot` |

**Fine-grained PATs** are preferred over classic tokens — grant only the repositories and permissions you actually need.

---

## Downloads

| Platform | Binary |
|---|---|
| Linux x64 | [github-ops-mcp-linux-x64](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-linux-x64) |
| macOS ARM64 | [github-ops-mcp-macos-arm64](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-macos-arm64) |
| Windows x64 | [github-ops-mcp-windows-x64.exe](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-windows-x64.exe) |

All binaries are self-contained — no Python, no dependencies, no install required.

---

## License

MIT (c) 2026 Solodeveloper52
