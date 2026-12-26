# Using another agent

Only Claude has been tried so far. Other agents should work if they can run commands and use MCP tools.

## Resolve connection

The installer asks which agent you use and saves the connection in that agent's settings. These are the places on a Mac:

| Agent | Settings file | Works in | Status |
|---|---|---|---|
| Claude Desktop, including its Code tab | `~/Library/Application Support/Claude/claude_desktop_config.json` | The whole app | Tested |
| Claude Code in a terminal | `.mcp.json` in this folder | This project | Not tested |
| Codex | `~/.codex/config.toml` | Every project | Not tested |
| Cursor | `~/.cursor/mcp.json` | Every project | Not tested |
| VS Code (Copilot) | `.vscode/mcp.json` in this folder | This project | Not tested |

For more agents, and for Windows and Linux, see the connector's [install guide](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/install.md#supported-mcp-clients).

Run the installer from this project's main folder. The settings contain paths on your computer, so don't share them.

## Rules and skills

| File | Purpose |
|---|---|
| `AGENTS.md` | The rules, for any agent |
| `.agents/skills/` | The skills, for any agent |
| `CLAUDE.md`, `.claude/skills/` | Point Claude Code to the two above |

Make changes in `AGENTS.md` and `.agents/skills/` only. If your agent doesn't find the skills, ask it to read `.agents/skills/edit-video/SKILL.md`.
