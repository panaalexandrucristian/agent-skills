# JetBrains MCP — Full Tool Mapping

Reference for `jetbrains-mcp` skill. Read this when you need an MCP tool not listed in SKILL.md's high-frequency section.

## Full mapping

| Operation | Use this MCP tool | Instead of |
|---|---|---|
| Symbol rename across codebase | `rename_refactoring` | `Edit` text-replace (misses references, breaks imports) |
| Find files by name | `find_files_by_name_keyword` | `glob` / `find` |
| Find files by glob | `find_files_by_glob` | `find` |
| Search text content | `search_in_files_by_text` | `grep` / `rg` |
| Search by regex | `search_in_files_by_regex` | `grep -E` / `rg` |
| Lint / inspection / type errors | `get_file_problems` | running linters manually |
| Symbol docs & declaration / go-to-def | `get_symbol_info` | grepping for `class X`/`fun X` |
| Reformat a file | `reformat_file` | running formatter manually |
| Read a file | `get_file_text_by_path` | `Read` (either works) |
| Open a file in editor (for the user) | `open_file_in_editor` | — |
| List run/debug configs | `get_run_configurations` | reading `.idea/runConfigurations/` |
| Execute a run config | `execute_run_configuration` | reconstructing the command in `Bash` |
| Build the project | `build_project` | reconstructing the build command |
| Project structure / modules | `get_project_modules`, `get_project_dependencies` | parsing build files |
| List directory tree | `list_directory_tree` | `find` / `ls -R` |
| Currently open files | `get_all_open_file_paths` | — |
| Create a new file | `create_new_file` | `Write` (either works; MCP triggers IDE indexing) |
| Replace text in a file | `replace_text_in_file` | `Edit` (use Edit only for multi-hunk edits where diff readability matters) |

## Always pass `projectPath`

When a tool accepts `projectPath`, **always pass it** — disambiguates multi-project IDE windows. Line/column are **1-based**.

## Troubleshooting

If `claude mcp list` shows `jetbrains` not connected, the IDE isn't running or the plugin is disabled: Settings | Plugins → MCP Server, then Settings | Tools | MCP Server → Enable.

`execute_terminal_command` requires IDE confirmation per call (unless Brave Mode is enabled in Settings | Tools | MCP Server) and caps output at 2000 lines.
