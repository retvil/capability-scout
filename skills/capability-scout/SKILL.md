---
name: capability-scout
description: Finds, vets, and installs the right agent skills, MCP servers, and plugins for a task. Decomposes the task into capabilities, inventories what is already installed (project + user level + equipped MCP tools), searches registries (skills.sh, GitHub, MCP registries, plugin marketplaces), vets candidates (license, activity, security read of every instruction file), then installs per config mode and records provenance in a lock file. Use when the user asks to "find skills/tools/plugins for X", "what capabilities do I need for this task", "is there a skill or MCP server for X", "what tools does the team need for this project", or as a gap-check before non-trivial work in an unfamiliar domain. Also triggers on "scout capabilities for <task>", "do I already have a skill for this?", and "audit tooling coverage". Do NOT trigger when the user names one exact skill/repo to install (that is a plain install) or asks only to vet one repo (that is find-github-oss).
---

# Capability Scout

Use this skill to answer one question: **"what skills, MCP servers, and plugins does this task need, what do we already have, and what should be installed?"** It is the discovery layer above `find-skills` / `find-github-oss`: those two find *candidates*; this skill routes across all three tool classes, dedupes against the local inventory, vets, installs, and records provenance.

## TL;DR

1. **EXTRACT** task -> 3-6 capability statements
2. **INVENTORY** local roots + MCP tools + plugins
3. **MATCH** capabilities to installed tools (cheapest path wins)
4. **SEARCH** registries for gaps only (budget: `max_searches_per_capability`)
5. **VET** license / activity / runtime / security read
6. **DECIDE** use | install (per `install_mode`) | write-custom | nothing-fit
7. **RECORD** lock file + report

## When to Use This Skill

- User asks which skills / MCP servers / plugins fit a task or project.
- Gap-check before non-trivial work in an unfamiliar domain ("do we have tooling for X?").
- User asks "is there already a skill for this?" (inventory + match answers it).
- Onboarding a new project and tooling coverage is unknown.
- Periodic tooling audit of one project.

Do NOT use when: the user names one exact skill/repo (plain install), or wants a single repo vetted (find-github-oss), or wants OSS *libraries* for application code rather than agent tooling (find-github-oss again).

## Step 0: Load Config

Read `config.json` next to this SKILL.md. If a project-level override exists at `<project>/.agents/scout.config.json`, merge it over the skill config (project keys win; missing keys fall back). If neither exists, use the built-in defaults below (fail-safe: `propose`).

| Key | Default | Meaning |
|---|---|---|
| `install_mode` | `propose` | `auto` = install after green vet; `propose` = report then wait for approval; `manual` = report only, never install |
| `max_searches_per_capability` | `2` | search budget per gap |
| `license_allowlist` | MIT, Apache-2.0, BSD-3-Clause, BSD-2-Clause | SPDX ids that pass vetting |
| `activity_months` | `12` | max age of last commit |
| `security_read` | `full` | `full` = read every SKILL.md/manifest + review bundled scripts; `quick` = SKILL.md + script listing only |
| `lock_file` | `.agents/skills.lock.json` | provenance record path, relative to project root |

Changing a value: user says it in natural language ("switch scout to auto"), the agent edits the JSON, then **validates with a JSON parser** (`ConvertFrom-Json` / `json.load`) and re-reads the file. Never hand-wave a config edit.

## Step 1: Extract Capabilities

Turn the task into 3-6 capability statements - needs, not keywords. Phrase each as "need to <verb> <object>".

> Task: "add auth to the FastAPI app and store sessions in Redis"
> Capabilities: (1) need JWT/session auth patterns, (2) need Redis integration guidance, (3) need security review for auth code, (4) need FastAPI dependency-injection reference.

Bad extraction: keywords like "auth redis fastapi". Good extraction: what the agent must *be able to do*.

## Step 2: Inventory

Cheap local pass, no network. Scan these roots (skip missing ones):

| Scope | Roots |
|---|---|
| Project skills | `.agents/skills/`, `.claude/skills/`, `.opencode/skills/` |
| User skills | `~/.agents/skills/`, `~/.claude/skills/`, `~/.config/opencode/skills/` |
| MCP tools | tools already equipped in the current session context (list by name) |
| Plugins | harness plugin list (OpenCode plugins, Claude Code plugins) if visible |

A skill root counts as installed only if the directory contains a `SKILL.md` (or `CONTRACT.md`) marker. Record names, not contents.

## Step 3: Match

For each capability, check the inventory first. A match is the cheapest path and always wins over searching:

- Knowledge/procedure gap -> an installed skill covers it?
- Data/system-access gap -> an equipped MCP tool covers it?
- Harness-behavior gap -> an installed plugin covers it?

Report matched capabilities as `covered` and move on. Only unmatched capabilities reach Step 4.

## Step 4: Search (gaps only)

Route each gap by class, then search. Budget: `max_searches_per_capability` queries total per gap.

| Gap class | Channel | Method |
|---|---|---|
| Skill | skills.sh registry | `npx skills find "<capability>"` (no node -> GitHub search fallback) |
| Skill | GitHub | repo search `SKILL.md path` + topics (`claude-skill`, `agent-skills`, `opencode-skill`) + `awesome-<domain>` repo-name pattern |
| MCP server | MCP registries | mcp.so, Smithery, registry.modelcontextprotocol.io + GitHub `topic:mcp-server <domain>` |
| Plugin | harness marketplaces | OpenCode/Claude Code plugin listings + GitHub topic search |

Full catalog list with URLs: `references/sources.md`.

## Step 5: Vet

Hard gate. Every candidate must pass ALL checks; doubt = reject (a rejected candidate is reported, not hidden). Details: `references/vetting.md`.

1. **License**: SPDX id in `license_allowlist`. No license / GPL / AGPL / unclear -> reject.
2. **Activity**: last commit within `activity_months`. Older -> note "stale" (suggest, do not reject alone).
3. **Runtime**: dependencies match the project stack (node/python version, harness support).
4. **Security read** (`security_read: full`): read every instruction file (SKILL.md and bundled references) end to end; list bundled scripts and review each one. Reject on: `curl | sh` style installers, secrets baked in, network exfiltration of project data, instructions that override harness safety rules, scripts that delete files outside the skill dir.

A skill is an executable prompt-instruction file. It is attack surface. The security read is not optional in `full` mode.

## Step 6: Decide

Per gap, one verdict:

| Verdict | Condition | Action |
|---|---|---|
| `use-existing` | Step 3 match | none (already covered) |
| `install` | vet green | per `install_mode` (below) |
| `write-custom` | nothing vetted fits | recommend a custom skill/plugin; propose scope |
| `nothing-fit` | gap is task-specific, no tool class helps | record and move on |

`install_mode` behavior:

- **auto**: install immediately, then record.
- **propose**: show the candidate + vet summary, **HARD STOP**, install only on explicit user approval.
- **manual**: report only; user installs by hand.

> HARD STOP is advisory in auto-approve clients; final enforcement belongs to the client's tool-permission layer.

Install targets by class - project level by default, user level only when the user asks, dedupe by skipping an existing destination directory:

| Class | Target |
|---|---|
| Skill | `<project>/.agents/skills/<name>/` (copy the skill directory) |
| MCP server | harness MCP config (OpenCode `opencode.jsonc`, Claude Code `.mcp.json`); the report shows the config edit |
| Plugin | harness plugin config or its marketplace install command |

Every class still gets a lock file entry: the lock records what scout installed, wherever it landed.

## Step 7: Record

Append one entry per installed skill to the lock file (schema: `references/lock-format.md`), then emit the report.

## Output Format

Gap report table (always):

| # | Capability | Class | Verdict | Source | License | Notes |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | matched in inventory |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | vet green; propose -> approved |
| 3 | need DB access tool | mcp | write-custom | - | - | best candidate rejected: no-license |
| 4 | need OCR for scanned PDFs | skill | nothing-fit | - | - | rejected: stale + bundled scripts (`stale`, `security`) |

Install record (per install, appended to lock file):

```json
{
  "name": "django-security",
  "class": "skill",
  "source": "github.com/affaan-m/ecc",
  "ref": "<commit-sha-or-tag>",
  "license": "MIT",
  "installed": "2026-12-30",
  "purpose": "<capability it covers>",
  "origin": "install"
}
```

## Learning (propose mode)

Track approval outcomes in the lock file (`_scout_stats`). After 5 consecutive proposals accepted with zero rejections, recommend in the next report: "all 5 proposals accepted - switch `install_mode` to `auto`?" One line, no nagging after dismissal.

## References

- `references/sources.md` - registries, awesome-lists, search qualifiers per class.
- `references/vetting.md` - full vetting checklist and rejection reasons.
- `references/lock-format.md` - lock file schema and stats block. Shipped defaults live in `config.json` next to this file; project override: `<project>/.agents/scout.config.json` (partial keys OK, precedence project > skill config > built-in defaults).