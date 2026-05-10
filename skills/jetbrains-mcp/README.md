# jetbrains-mcp

Routes code-search, rename, lint, reformat, and refactoring operations through the JetBrains IDE MCP server (`mcp__jetbrains__*`) instead of `Bash`/`Grep`/`Edit` whenever the IDE is running.

## What it does

When your project is open in a JetBrains IDE (IntelliJ, PyCharm, WebStorm, Android Studio, Rider, GoLand, RubyMine, CLion, PhpStorm — 2025.2+) and the MCP Server plugin is enabled, this skill makes the agent prefer IDE-backed tools that are faster and more accurate than shell equivalents:

- **Rename** symbols → `rename_refactoring` (context-aware, updates all references and imports — never `Edit` text-replace)
- **Search code** ("find usages", "grep for X") → `search_in_files_by_text` / `search_in_files_by_regex` (uses IDE index, respects project excludes)
- **Find files** → `find_files_by_name_keyword` / `find_files_by_glob`
- **Lint / inspections / type errors** → `get_file_problems` (runs IntelliJ's full inspection profile)
- **Symbol docs / go-to-def** → `get_symbol_info`
- **Reformat** → `reformat_file` (matches IDE code style)
- **Build / run configurations** → `build_project`, `execute_run_configuration`

The skill also includes guardrails against common rationalizations ("only 3 usages, Edit is faster", "I already drafted the grep command", time pressure, etc.) and falls back gracefully when the IDE isn't connected.

## Install

```bash
npx skills add panaalexandrucristian/agent-skills --skill jetbrains-mcp
```

Works on macOS, Linux, and Windows. Compatible with Claude Code, Cursor, Codex, OpenCode, and other agents that follow the [Agent Skills](https://github.com/vercel-labs/skills) specification.

## Requirements

- A JetBrains IDE 2025.2+ with the **MCP Server** plugin enabled (Settings | Plugins → MCP Server, then Settings | Tools | MCP Server → Enable)
- The `jetbrains` MCP server configured in your agent (verify with `claude mcp list`)

## Files

- [`SKILL.md`](SKILL.md) — main skill (behavioral guidance + high-frequency tools)
- [`references/tool-mapping.md`](references/tool-mapping.md) — full 19-tool reference (loaded only when the agent needs a less-common tool)
