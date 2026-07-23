# CLAUDE.md

This repo is only a launchpad. All real work happens on a remote VM sandbox reached through the Boxel MCP server — never here.

## Session start

1. The user must name the target VM. If they didn't, call `mcp__Boxel__describe` (no args) to list the fleet and ask them to pick one.
2. Bind a session to the chosen VM: `mcp__Boxel__session` with `{"action": "create", "vm": "<name>"}`.

## Working rules

- Route every subsequent operation — file reads/writes/edits, Bash, Glob, Grep, everything — through `mcp__Boxel__invoke`, passing the bound session. Paths resolve on the VM's filesystem.
- Never edit files in this repo or run commands in your local sandbox, except when:
  - the user explicitly asks, or
  - you need local scratch tooling to interact with the Boxel MCP more effectively.
- Call `mcp__Boxel__describe` with `{"vm": "<name>"}` if you need the VM's tool schemas, permission policy, or limits.
