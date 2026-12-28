---
name: idea-code-intelligence
description: Use IntelliJ IDEA MCP semantic code intelligence automatically for code navigation, symbol and usage analysis, implementations, call or type hierarchies, IDE diagnostics, and safe refactoring. Apply when understanding or changing repository code benefits from IDE semantics; do not apply to git-only work, build commands, simple file reading, or non-code artifacts. Runs a default availability check first (server connected, project open, index ready) and falls back to text search when the IDE is unavailable.
---

# IDEA Code Intelligence

Prefer the JetBrains `intellij_index` MCP server for semantic code operations when its tools are mounted and the relevant project is open in a JetBrains IDE. The MCP bridge exposes the IDE tools under qualified names `mcp__<serverName>__ide_*`; in the current deployment `<serverName>` is `jetbrains` (e.g. `mcp__jetbrains__ide_find_references`). Resolve the actual prefix from the tool catalog — never attempt a tool that is not mounted.

## Default status detection

At the start of a relevant task, run one cheap detection pass; do not repeat it within the same uninterrupted task unless the IDE state may have changed:

1. **Tool presence.** Inspect the mounted tool catalog for `mcp__*__ide_*` tools. If none are present, the MCP server is not connected — skip the rest of this section and go straight to repository tools (`rg`, file inspection). Do not attempt the calls below: the tools do not exist.
2. **Project open.** Call `mcp__<serverName>__ide_project_status`, passing the current repository root as `project_path` (include it whenever multiple projects may be open).
3. **Index ready.** If the project is open, call `mcp__<serverName>__ide_index_status` for the same path.
4. **Use or fall back.** Use the semantic tools only when the project is open and indexing is ready. If any step fails — unreachable server, project closed, indexing blocks the operation, or a tool call errors — continue with `rg` and ordinary file inspection. Mention the fallback only when it reduces confidence or capability; never block ordinary work on it.

## Tool routing

- Locate declarations: `mcp__<serverName>__ide_find_class`, `mcp__<serverName>__ide_find_file`, `mcp__<serverName>__ide_find_definition`.
- Semantic relationships: `mcp__<serverName>__ide_find_references`, `mcp__<serverName>__ide_find_implementations`, `mcp__<serverName>__ide_find_super_methods`.
- Execution and inheritance analysis: `mcp__<serverName>__ide_call_hierarchy`, `mcp__<serverName>__ide_type_hierarchy`.
- IDE-visible errors and warnings: `mcp__<serverName>__ide_diagnostics`.
- IDE-scoped text search (code/comment/string filtering): `mcp__<serverName>__ide_search_text`.
- Call `mcp__<serverName>__ide_sync_files` only when files changed outside the IDE and semantic results appear stale.

Use the current repository root for `project_path`, and project-relative paths for tool parameters that request a file.

## Mutating operations

Use `mcp__<serverName>__ide_refactor_rename`, `mcp__<serverName>__ide_refactor_safe_delete`, or `mcp__<serverName>__ide_move_file` only when the user has requested the corresponding code change and the target is unambiguous. Analysis alone does not authorize refactoring or deletion.

After an IDE refactoring, inspect the reported affected files and validate proportionally with `mcp__<serverName>__ide_diagnostics` and, when appropriate, the repository's build or focused tests. Never force a safe delete merely to bypass reported usages unless the user explicitly authorizes that risk.