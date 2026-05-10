---
name: jetbrains-mcp
description: Use when working in a project opened in a JetBrains IDE (IntelliJ, PyCharm, WebStorm, Android Studio, Rider, GoLand, RubyMine, CLion, PhpStorm — 2025.2+) and you need to find files, find usages, find references, find callers, grep for code, rename symbols, go to definition, check lint warnings / inspection errors / type problems, get symbol docs, reformat code, or run/build configurations. Prefer the `jetbrains` MCP server's tools over your agent's shell / search / text-replace fallbacks whenever the IDE is connected.
compatibility: Requires a JetBrains IDE 2025.2+ with the MCP Server plugin enabled and the `jetbrains` MCP server configured in your agent. Tool naming conventions for MCP and built-in shell/edit tools vary by agent (Claude Code, Codex, Gemini CLI, Cursor, OpenCode) — see "Platform notes" section.
license: MIT
---

# JetBrains MCP Server

## When to invoke this skill

**Invoke proactively, BEFORE the first action**, whenever you're about to:
- Rename a symbol, class, function, variable, or file
- Search code by text/regex ("find usages", "find references", "grep for X")
- Search files by name
- Inspect lint / warnings / problems / type errors
- Go to definition, find callers, look up symbol docs
- Reformat a file
- Run or build a project configuration

If the `jetbrains` MCP server's tools appear in your tool list (under your agent's MCP naming convention), invoke this skill **first**. Do not skip under time pressure, simplicity bias, or familiarity with shell/edit fallbacks — those are exactly the conditions where the wrong tool gets picked.

If the `jetbrains` MCP tools are NOT in your tool list, skip the skill and use your agent's shell/search/edit tools normally.

## Core rule

If a `jetbrains` MCP tool exists for the operation, prefer it over your agent's shell-based or text-based fallbacks. The IDE's index, inspections, and refactoring engine are faster and more accurate than shell equivalents.

## High-frequency tools

Use the `jetbrains` MCP server's:

- `rename_refactoring` — for renames
- `search_in_files_by_text` — for text search
- `search_in_files_by_regex` — for regex search
- `find_files_by_name_keyword` — for name-based file search
- `get_file_problems` — for lint / inspection / type errors
- `get_symbol_info` — for symbol docs / go-to-definition
- `reformat_file` — for reformatting

For other operations (build, run configs, directory tree, project structure, file open/create, replace text, `projectPath` notes, troubleshooting), read [`references/tool-mapping.md`](references/tool-mapping.md) in this skill directory.

## When NOT to use the `jetbrains` MCP tools

- **Files outside the project root** — `get_file_problems` and many tools only work inside the project. Use your agent's shell/file-read tools.
- **Binary files** — the `jetbrains` MCP cannot read them; use your agent's native file-read tool (which typically handles images/PDFs) or shell.
- **Ordinary shell work** — use your agent's shell tool, not the IDE's `execute_terminal_command` (which usually requires user confirmation per call).

## User-specified tools

If the user names a specific CLI tool (e.g. "run rg", "use grep"), **honor it** — don't silently substitute. You may mention the MCP equivalent once, then proceed with what they asked.

## Common rationalizations to refuse

| Excuse | Reality |
|---|---|
| "Only 3 usages, a text-replace edit is faster" | Text replace breaks imports / string references. `rename_refactoring` is also fast. |
| "I already drafted the sed/grep command" | Sunk cost. Discard the draft and use the MCP tool. |
| "I'm more comfortable with my agent's edit/grep" | Familiarity bias — the rule exists because comfort tools cause subtle misuse. |
| "Standup in 90 seconds, just go" | Time pressure is exactly when the wrong tool gets picked. One skill activation costs ~1s. |
| "Senior said grep is more reliable" | IDE indexes auto-refresh. MCP search respects project excludes (build/, .gradle/, node_modules/). |
| "It's just one file" | Doesn't matter — same rules apply. |

## Platform notes

This skill works on any agent that supports the Agent Skills specification (Claude Code, Codex, Gemini CLI, Cursor, OpenCode, etc.). Tool naming conventions differ:

| Agent | `jetbrains` MCP tool prefix in tool list | Skill activation tool |
|---|---|---|
| Claude Code | `mcp__jetbrains__<name>` | `Skill` |
| Codex | provider-specific (check tool list) | `skill` |
| Gemini CLI | provider-specific (check tool list) | `activate_skill` |
| Cursor / OpenCode | provider-specific (check tool list) | auto via description match |

When this skill says "use `rename_refactoring`", look up the equivalent in your agent's tool list — the MCP tool name itself (e.g. `rename_refactoring`) is constant; only the prefix varies.
