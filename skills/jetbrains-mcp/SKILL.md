---
name: jetbrains-mcp
description: Use when working in a project opened in a JetBrains IDE (IntelliJ, PyCharm, WebStorm, Android Studio, Rider, GoLand, RubyMine, CLion, PhpStorm — 2025.2+) and you need to find files, find usages, find references, find callers, grep for code, rename symbols, go to definition, check lint warnings / inspection errors / type problems, get symbol docs, reformat code, or run/build configurations. Prefer `mcp__jetbrains__*` tools over Bash/Grep/Edit equivalents whenever the IDE is connected.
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

If `mcp__jetbrains__*` tools appear in your tool list, invoke this skill **first**. Do not skip under time pressure, simplicity bias, or familiarity with `Edit`/`grep` — those are exactly the conditions where the wrong tool gets picked.

If `mcp__jetbrains__*` tools are NOT in your tool list, skip the skill and use Bash/Grep/Edit normally.

## Core rule

If a `mcp__jetbrains__*` tool exists for the operation, prefer it over Bash/Grep/Edit.

## High-frequency tools

- Rename → `mcp__jetbrains__rename_refactoring`
- Text search → `mcp__jetbrains__search_in_files_by_text`
- Regex search → `mcp__jetbrains__search_in_files_by_regex`
- Find files by name → `mcp__jetbrains__find_files_by_name_keyword`
- Lint / inspections → `mcp__jetbrains__get_file_problems`
- Symbol docs / go-to-def → `mcp__jetbrains__get_symbol_info`
- Reformat → `mcp__jetbrains__reformat_file`

For other operations (build, run configs, directory tree, project structure, file open/create, replace text, `projectPath` notes, troubleshooting), read `tool-mapping.md` in this skill directory.

## When NOT to use MCP tools

- **Files outside the project root** — `get_file_problems` and many tools only work inside the project. Use Bash/Read.
- **Binary files** — MCP cannot read them; use `Read` (handles images/PDFs) or `Bash`.
- **Ordinary shell work** — use `Bash`, not `execute_terminal_command` (which needs IDE confirmation per call).

## User-specified tools

If the user names a specific CLI tool (e.g. "run rg", "use grep"), **honor it** — don't silently substitute. You may mention the MCP equivalent once, then proceed with what they asked.

## Common rationalizations to refuse

| Excuse | Reality |
|---|---|
| "Only 3 usages, Edit is faster" | Text replace breaks imports/string references. `rename_refactoring` is also fast. |
| "I already drafted the sed/grep command" | Sunk cost. Discard the draft and use the MCP tool. |
| "I'm more comfortable with Edit/grep" | Familiarity bias — the rule exists because comfort tools cause subtle misuse. |
| "Standup in 90 seconds, just go" | Time pressure is exactly when the wrong tool gets picked. One Skill invocation costs ~1s. |
| "Senior said grep is more reliable" | IDE indexes auto-refresh. MCP search respects project excludes (build/, .gradle/, node_modules/). |
| "It's just one file" | Doesn't matter — same rules apply. |
