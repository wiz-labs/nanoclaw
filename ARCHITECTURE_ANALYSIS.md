# NanoClaw Architecture Analysis

## Overview
**Language:** TypeScript | **Production LOC:** 9,956 | **Test LOC:** ~3,500

NanoClaw is a container-isolated personal AI agent built on the Claude Agent SDK, focused on security through process isolation.

## Component Breakdown by LOC

| Component | LOC | % | Description |
|-----------|-----|---|-------------|
| Skills engine | 2,986 | 30.0% | Skill apply/update/replay/rebase/uninstall, git merge, state tracking |
| Setup wizard | 1,831 | 18.4% | Environment setup, container build, WhatsApp auth, service install |
| Agent runner (in-container) | 873 | 8.8% | Claude Agent SDK query(), IPC polling, bash hook sanitization |
| Container runner | 686 | 6.9% | Docker run with volume mounts, stdin/stdout streaming |
| Database (SQLite) | 669 | 6.7% | Messages, scheduled tasks, task logs, sessions |
| Core orchestrator | 532 | 5.3% | Main loop: poll messages → route → queue → spawn containers |
| Mount security | 419 | 4.2% | External allowlist validation, symlink resolution |
| IPC system | 387 | 3.9% | File-based IPC between host and containers |
| WhatsApp channel | 378 | 3.8% | Baileys integration, group sync |
| Group queue | 357 | 3.6% | Per-group concurrency control, idle timeout |
| Task scheduler | 256 | 2.6% | Cron/interval/once scheduling |
| Other (config, types, logging, routing) | 582 | 5.8% | Supporting infrastructure |

## Architecture
- **Pattern:** Host process polls WhatsApp, spawns ephemeral Docker containers for agent execution
- **Security:** Container isolation (primary boundary), external mount allowlist, credential sanitization
- **Agent:** Claude Agent SDK `query()` with bash, browser, filesystem, web tools
- **IPC:** File-based communication between host and containers with authorization checks
- **Skills:** Code transformation via git-merge-based skill application system

## Strengths
- Container isolation as primary security boundary
- Per-group session isolation with IPC authorization
- Skills engine enables AI-driven code transformation
- Browser automation via CDP (Chromium in container)

## Limitations
- Hardcoded to Anthropic Claude Agent SDK (no multi-model)
- WhatsApp-only channel (others via skills)
- Single-provider lock-in
