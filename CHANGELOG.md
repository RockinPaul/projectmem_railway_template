# Changelog

## 2026-12 — projectmem 0.3.7

- `projectmem==0.3.7` (was 0.3.4); `mcp==2.2.0` unchanged (0.3.7 still accepts `mcp<3`).
- Two new MCP tools, 19 in all: `start_session()` returns the rules, the memory summary and the current plan in one call, and `precheck_files(file_paths)` checks several files at once.
- `record_attempt` and `record_fix` now need the `issue_id` while more than one issue is open, so parallel sessions stop writing onto each other's issues. With one open issue it can still be omitted.
- Upstream fixes since 0.3.4: precheck matches a file however its path is spelled and now counts partial attempts and failures older than 30 days, `get_issue("1")` finds issue 0001, long entries are clipped in the summary, write tools reply with the new id instead of echoing the text, and private keys are redacted whole.
- The new `pjm init --agent`, `pjm import` and edit hook are local-machine features and do not apply to the hosted server.

### Upgrading an existing deployment

Applying the update rebuilds the image and keeps the volume; events are not migrated or rewritten. Projects created by an earlier version keep their old `AI_INSTRUCTIONS.md`, which differs from 0.3.7's only by asking agents for shorter records. To refresh it, run `pjm init --no-watch --no-hooks --no-backfill --no-claude-md --no-mcp-config --no-structure --no-stack-detect` inside `/data/projects/NAME` (for example over `railway ssh`); the old copy is kept as `AI_INSTRUCTIONS.md.bak`. New projects get the current file automatically. Check `/health` afterwards; it reports the running projectmem version.

## 2026-11 — projectmem 0.3.4

- `projectmem==0.3.4` (was 0.3.2); `mcp==2.2.0` unchanged (0.3.4 accepts `mcp<3`).
- Upstream fixes since 0.3.2: the summary no longer grows without bound, commits are filed under the code they change, stale-memory warnings no longer depend on the server's time zone, an unknown issue id no longer breaks later commands, a memory path reached through a symlinked folder is matched, and `precheck` no longer slows down as a project ages.

## 2026-09 — initial release, projectmem 0.3.2

- One service built from `Dockerfile`: `python:3.12-slim`, git, `projectmem==0.3.2`, `mcp==2.2.0`.
- `serve.py` exposes the upstream MCP server over Streamable HTTP at `/mcp`, adds `/health`, requires `Authorization: Bearer <MCP_TOKEN>`, and disables the SDK's DNS-rebinding guard, which otherwise answers 421 behind Railway's proxy.
- `entrypoint.sh` creates and registers the projects listed in `PROJECTMEM_PROJECTS` under `/data/projects/<name>` and makes the first one active.
- Volume at `/data`; `PROJECTMEM_HOME=/data/home`.

### Upgrading an existing deployment

projectmem's event schema is plain JSON lines and has been stable since 0.1; upstream migrates its registry file in place and keeps a `.bak`. Applying a template update redeploys the service with the new pins and never touches the volume. Check `/health` afterwards; it reports the running projectmem version.
