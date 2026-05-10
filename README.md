# agent-skills

Reusable skills for Claude Code, Cursor, Codex, OpenCode, and other agents that follow the [Agent Skills](https://github.com/vercel-labs/skills) specification.

## Install

Requires Node.js. Works on macOS, Linux, and Windows.

```bash
# Install all skills
npx skills add panaalexandrucristian/agent-skills

# Install a specific skill
npx skills add panaalexandrucristian/agent-skills --skill jetbrains-mcp
```

## Skills

### `jetbrains-mcp`

Routes code-search, rename, lint, and reformat operations through the JetBrains IDE MCP server (`mcp__jetbrains__*`) instead of `Bash`/`Grep`/`Edit` whenever the IDE is running. Faster and more accurate because it uses the IDE's index, inspections, and refactoring engine.

Triggers on: rename, find usages/references/callers, grep for code, find files by name, lint warnings / inspection errors, go to definition, reformat, run/build configurations.

Requires the JetBrains MCP Server plugin (IntelliJ/PyCharm/WebStorm/Android Studio/Rider/GoLand/RubyMine/CLion/PhpStorm 2025.2+) and the `jetbrains` MCP server configured in your agent.

## License

MIT
