<img src="assets/icon-256.png" width="96" height="96" alt="Synth Agent Remote icon">

# Synth Agent Remote

Local-first remote control for Cursor/VS Code agentic coding sessions via Telegram, MCP, and Cursor hooks.

## Quick start

See [docs/setup.md](docs/setup.md) for full setup instructions.

```bash
pnpm install
pnpm build
pnpm test
```

## Packages

| Package | Description |
|---------|-------------|
| `@synthet/synth-agent-remote-shared` | Types, Zod schemas, parsers, utilities |
| `@synthet/synth-agent-remote-bridge` | Local orchestrator service |
| `@synthet/synth-agent-remote-telegram-bot` | Telegram Bot API adapter |
| `@synthet/synth-agent-remote-mcp-server` | MCP server `agent-remote-control` |
| `@synthet/synth-agent-remote-hooks` | Cursor hook scripts |
| `@agent-remote/vscode-extension` | VS Code extension |
| `@agent-remote/cursor-extension` | Cursor-specific integration |

## Documentation

- [Setup](docs/setup.md)
- [Architecture](docs/architecture.md)
- [Security](docs/security.md)
- [AI workflow (agents)](docs/ai-workflow/README.md)
- [AGENTS.md](AGENTS.md)
