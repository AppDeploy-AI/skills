# AppDeploy Skills

Deploy apps with frontend, backend, cron jobs, database, file storage, AI capabilities, auth, and notifications, and get back a live public URL instantly.

Works with [Claude Code](https://claude.ai), [OpenAI Codex](https://openai.com/codex), and any AI coding assistant that supports skills.

Learn more at [appdeploy.ai](https://appdeploy.ai).

## Skills

| Platform | Path | Format |
|----------|------|--------|
| Claude Code | [`skills/claude/`](./skills/claude/) | [Claude Skills](https://github.com/anthropics/skills) |
| OpenAI Codex | [`skills/openai/`](./skills/openai/) | [OpenAI Agent Skills](https://github.com/openai/skills) |
| JetBrains AI Assistant | [`skills/jetbrains/`](./skills/jetbrains/) | [JetBrains skills catalog](https://github.com/JetBrains/skills) |
| Any (performance review) | [`skills/optimize/`](./skills/optimize/) | Agent Skills (`SKILL.md` + `references/`) |

## Quick Start

### Claude Code

Copy `skills/claude/SKILL.md` into your project's `.claude/skills/appdeploy/` directory:

```bash
mkdir -p .claude/skills/appdeploy
cp skills/claude/SKILL.md .claude/skills/appdeploy/SKILL.md
```

### Performance optimization skill

`skills/optimize/` teaches the agent to find and fix the 17 most common performance issues in AppDeploy apps (full-table scans, truncated list reads, N+1 queries, unbatched writes, polling, unbounded growth, and more). Install it next to the main skill:

```bash
mkdir -p .claude/skills/appdeploy-optimize
cp -r skills/optimize/* .claude/skills/appdeploy-optimize/
```

### OpenAI Codex

Copy the `skills/openai/` directory into your project's `.codex/skills/` directory:

```bash
mkdir -p .codex/skills/appdeploy
cp -r skills/openai/* .codex/skills/appdeploy/
```

### JetBrains AI Assistant

`skills/jetbrains/` packages the same skill in the [JetBrains skills catalog](https://github.com/JetBrains/skills) format. In JetBrains IDEs, skills are managed under **Settings | Tools | AI Assistant | Skills**.

## MCP Server

AppDeploy is also available as an MCP server at `https://api-v2.appdeploy.ai/mcp` — see the [MCP docs](https://appdeploy.ai/mcp-docs) for setup instructions.

## License

MIT
