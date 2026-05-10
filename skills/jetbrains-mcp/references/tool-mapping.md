# JetBrains MCP — Full Tool Mapping

Reference for the `jetbrains-mcp` skill. Read this when you need a `jetbrains` MCP tool not listed in SKILL.md's high-frequency section.

All tool names below are the **MCP tool names** as exposed by the `jetbrains` MCP server. Look them up in your agent's tool list using its naming convention (e.g. `mcp__jetbrains__rename_refactoring` for Claude Code; the prefix differs for Codex, Gemini, Cursor, OpenCode — see SKILL.md "Platform notes").

## Full mapping

| Operation | `jetbrains` MCP tool | Use instead of your agent's |
|---|---|---|
| Symbol rename across codebase | `rename_refactoring` | text-replace edit (misses references, breaks imports) |
| Find files by name | `find_files_by_name_keyword` | shell `glob` / `find` |
| Find files by glob | `find_files_by_glob` | shell `find` |
| Search text content | `search_in_files_by_text` | shell `grep` / `rg` |
| Search by regex | `search_in_files_by_regex` | shell `grep -E` / `rg` |
| Lint / inspection / type errors | `get_file_problems` | running linters manually via shell |
| Symbol docs & declaration / go-to-def | `get_symbol_info` | grepping for `class X`/`fun X` |
| Reformat a file | `reformat_file` | running formatter manually via shell |
| Read a file | `get_file_text_by_path` | native file-read tool (either works) |
| Open a file in editor (for the user) | `open_file_in_editor` | — |
| List run/debug configs | `get_run_configurations` | reading `.idea/runConfigurations/` |
| Execute a run config | `execute_run_configuration` | reconstructing the command in shell |
| Build the project | `build_project` | reconstructing the build command |
| Project structure / modules | `get_project_modules`, `get_project_dependencies` | parsing build files |
| List directory tree | `list_directory_tree` | shell `find` / `ls -R` |
| Currently open files | `get_all_open_file_paths` | — |
| Create a new file | `create_new_file` | native file-write tool (either works; MCP triggers IDE indexing) |
| Replace text in a file | `replace_text_in_file` | native text-replace edit (use the native tool only for multi-hunk edits where diff readability matters) |

## Always pass `projectPath`

When a tool accepts `projectPath`, **always pass it** — disambiguates multi-project IDE windows. Line/column are **1-based**.

## Troubleshooting

If your agent's MCP listing command (e.g. `claude mcp list` for Claude Code) shows `jetbrains` not connected, the IDE isn't running or the plugin is disabled: **Settings | Plugins → MCP Server**, then **Settings | Tools | MCP Server → Enable**.

`execute_terminal_command` requires IDE confirmation per call (unless Brave Mode is enabled in **Settings | Tools | MCP Server**) and caps output at 2000 lines.
