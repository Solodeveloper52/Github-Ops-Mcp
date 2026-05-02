# GitHub Ops MCP

> **AI-native GitHub operations for organisations** — a production-grade [MCP](https://modelcontextprotocol.io) server that lets Claude, Copilot, Cursor, and any MCP-compatible AI client manage your GitHub org through natural language.

[![Release](https://img.shields.io/github/v/release/Solodeveloper52/Github-Ops-Mcp?style=flat-square)](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue?style=flat-square)](https://www.python.org/)

---

## What is this?

**GitHub Ops MCP** is a single-binary MCP server that exposes 140+ GitHub API operations as structured tools your AI assistant can call. Instead of clicking through the GitHub UI or writing scripts, you just ask:

> *"Archive all repos with no commits in the last 12 months — show me a preview first"*
> *"Rotate the Actions secret DEPLOY_KEY across all repos in my-org"*
> *"Which outside collaborators have write access to private repos?"*

Every mutation defaults to **dry-run** — you see exactly what will change before anything touches the API.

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
  -OutFile github-ops-mcp.exe
```

### Or use the install script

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
export GITHUB_TOKEN=ghp_your_token_here
github-ops-mcp          # starts MCP server on stdio (default)
```

```bash
# HTTP mode for debugging / multi-user
MCP_TRANSPORT=http MCP_PORT=8000 github-ops-mcp
```

---

## Connect to your AI client

### VS Code Copilot Chat

`.vscode/mcp.json`:

```json
{
  "servers": {
    "github-ops": {
      "type": "stdio",
      "command": "github-ops-mcp",
      "env": { "GITHUB_TOKEN": "${env:GITHUB_TOKEN}" }
    }
  }
}
```

### Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "github-ops": {
      "command": "github-ops-mcp",
      "env": { "GITHUB_TOKEN": "ghp_..." }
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
      "env": { "GITHUB_TOKEN": "${env:GITHUB_TOKEN}" }
    }
  }
}
```

---

## What can it do?

140+ tools across 32 domains:

| Domain | Highlights |
|---|---|
| **Repositories** | list, create, fork, archive, delete, search, topics, visibility |
| **Teams & Users** | CRUD teams, invite/remove members, role changes |
| **Actions** | workflow runs, jobs, artifacts, rerun, cancel, secrets |
| **Security** | secret scanning, code scanning, Dependabot alerts, GHAS |
| **Pull Requests** | list, create, merge, reviews, dismiss |
| **Issues** | list, create, update, comments, labels, milestones |
| **Environments** | create environments, deployments, deployment statuses |
| **Packages** | list, versions, delete, restore |
| **Audit Log** | query org audit events with cursor pagination |
| **Rulesets** | org and repo ruleset CRUD |
| **Copilot** | seat assignment and usage |
| **+ 21 more** | branch protection, checks, gists, releases, projects, discussions… |

---

## Safety-first design

| Feature | Details |
|---|---|
| **Dry-run by default** | All mutation tools return a preview with `dry_run=True` until you explicitly confirm |
| **Read-only mode** | `READ_ONLY=true` blocks every mutation server-wide |
| **Audit log** | Every tool call recorded in local SQLite — `github-ops://audit/runs` |
| **Toolset filtering** | `ENABLED_TOOLSETS=repositories,teams` — mount only what you need |
| **Tool exclusion** | `EXCLUDE_TOOLS=delete_repository,delete_team` — block specific tools |
| **Input sanitisation** | All inputs validated against GitHub's allowed character set |
| **Encrypted secrets** | Secrets NaCl-sealed locally — plain text never leaves the process |

---

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `GITHUB_TOKEN` | *(required)* | GitHub PAT or App token |
| `GITHUB_ORG` | `""` | Default org for tools that accept one |
| `MCP_TRANSPORT` | `stdio` | `stdio` or `http` |
| `MCP_PORT` | `8000` | HTTP port (when `MCP_TRANSPORT=http`) |
| `MCP_HOST` | `127.0.0.1` | HTTP bind address |
| `READ_ONLY` | `false` | Block all mutations |
| `ENABLED_TOOLSETS` | *(all)* | Comma-separated toolset names to enable |
| `EXCLUDE_TOOLS` | `""` | Comma-separated tool names to block |
| `POLICIES_PATH` | `config/policies.yaml` | Custom policy file |
| `AUDIT_DB_PATH` | `github_ops_audit.db` | SQLite audit log location |

---

## Downloads

| Platform | Binary |
|---|---|
| Linux x64 | [github-ops-mcp-linux-x64](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-linux-x64) |
| macOS ARM64 | [github-ops-mcp-macos-arm64](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-macos-arm64) |
| Windows x64 | [github-ops-mcp-windows-x64.exe](https://github.com/Solodeveloper52/Github-Ops-Mcp/releases/latest/download/github-ops-mcp-windows-x64.exe) |

All binaries are self-contained — no Python installation needed.

---

## License

MIT
