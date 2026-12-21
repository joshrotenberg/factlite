# Factlite plugin for Claude Code (experimental)

A Claude Code plugin that gives an agent a durable project store: one
writable Factlite store, `project`, served by `factlite-mcp`, and a skill that
teaches a starter schema for topics, decisions, notes and questions. Trial
results are in [the 2026-12-21 trial](../docs/trials/2026-12-21-agent-plugin.md).

## Install

```sh
cargo install --locked --path crates/factlite-rpc   # puts factlite-mcp on PATH
claude --plugin-dir plugin                          # load for one session
```

The store is `.factlite/project.sqlite` under the directory the host starts
the server in, which for Claude Code is the project directory. Add `.factlite/`
to that project's `.gitignore` unless you mean to commit it.

| Variable | Default | Meaning |
|---|---|---|
| `FACTLITE_STORE` | `$PWD/.factlite/project.sqlite` | Store file |
| `FACTLITE_MCP` | `factlite-mcp` | Server binary |
| `FACTLITE_AGENT` | `claude-code` | `agent` metadata on every transaction |

Everything written is permanent. Read the skill's permanence section and
[permanence](../docs/permanence.md) first.

## Codex

Untested. Codex reads stdio MCP servers from `~/.codex/config.toml`:

```toml
[mcp_servers.factlite]
command = "/path/to/factlite/plugin/bin/factlite-mcp-project"
env = { FACTLITE_STORE = "/path/to/project/.factlite/project.sqlite", FACTLITE_AGENT = "codex" }
```

Codex has no equivalent of the skill, so paste the skill's body into the
project's `AGENTS.md`, or point to it from there.
