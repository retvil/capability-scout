# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**Agent skill that finds, vets, and installs the right skills, MCP servers, and plugins for a task - with local inventory dedupe, a security read of every candidate, and provenance recording.**

**[🇬🇧 English](README.md)** | [🇷🇺 Русский](docs/README.ru.md) | [🇺🇦 Українська](docs/README.uk.md) | [🇰🇿 Қазақша](docs/README.kk.md) | [🇩🇪 Deutsch](docs/README.de.md) | [🇫🇷 Français](docs/README.fr.md) | [🇪🇸 Español](docs/README.es.md) | [🇯🇵 日本語](docs/README.ja.md) | [🇵🇱 Polski](docs/README.pl.md) | [🇹🇷 Türkçe](docs/README.tr.md) | [🇨🇳 中文](docs/README.zh.md) | [🇹🇼 繁體中文](docs/README.zh-TW.md)

## ✨ What it does

- 🔍 **Capability extraction:** decomposes a task into 3-6 capability statements ("need to <verb> <object>"), not keywords - so search matches what the agent must *do*, not what it must *say*.
- 📦 **Local inventory & dedupe:** scans project + user skill roots, equipped MCP tools, and plugins first. A capability already covered locally never costs a search.
- 🧩 **Three tool classes, one router:** skills (knowledge/procedure), MCP servers (data/system access), plugins (harness behavior) - each gap is routed to the right channel.
- 🛡️ **Security read:** every candidate's instruction files are read end to end and bundled scripts reviewed - a skill is an executable prompt-instruction file, i.e. attack surface.
- ⚙️ **Configurable install modes:** `auto` / `propose` / `manual` via `config.json`, with per-project override. Change it in natural language; the agent edits and JSON-validates.
- 📝 **Provenance lock file:** every install recorded with source, ref (commit sha/tag), license, date, and the capability it covers - machine-readable, diff-friendly, reusable by the next run.
- 📈 **Learning:** in `propose` mode, five consecutive accepted proposals trigger a one-line recommendation to switch to `auto`.

## 🚀 How to Use

Install the skill, then ask your agent:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

The agent will:
1. Extract capabilities from the task.
2. Inventory local skills, MCP tools, and plugins.
3. Match - covered capabilities are done, zero searches.
4. Search registries for the gaps only (budgeted).
5. Vet: license, activity, runtime, security read.
6. Decide per `install_mode` (HARD STOP in `propose`).
7. Record everything in the lock file + report.

## 🗺️ Workflow

| Step | Name | What happens |
|---|---|---|
| 0 | Config | load `config.json`, merge project override |
| 1 | Extract | task -> 3-6 capability statements |
| 2 | Inventory | project/user skill roots + MCP tools + plugins |
| 3 | Match | capability -> installed tool (cheapest path wins) |
| 4 | Search | gaps only; skills.sh, GitHub, MCP registries, marketplaces |
| 5 | Vet | license / activity / runtime / security read |
| 6 | Decide | use \| install (mode) \| write-custom \| nothing-fit |
| 7 | Record | lock file append + gap report |

## ⚙️ Configuration

`skills/capability-scout/config.json` ships with the skill:

```json
{
  "install_mode": "propose",
  "max_searches_per_capability": 2,
  "license_allowlist": ["MIT", "Apache-2.0", "BSD-3-Clause", "BSD-2-Clause"],
  "activity_months": 12,
  "security_read": "full",
  "lock_file": ".agents/skills.lock.json"
}
```

| Key | Default | Meaning |
|---|---|---|
| `install_mode` | `propose` | `auto` = install after green vet; `propose` = report then wait; `manual` = report only |
| `max_searches_per_capability` | `2` | search budget per gap |
| `license_allowlist` | MIT/Apache/BSD | SPDX ids passing Gate 1 |
| `activity_months` | `12` | max age of last commit |
| `security_read` | `full` | `full` = line-level script review; `quick` = SKILL.md + listing |
| `lock_file` | `.agents/skills.lock.json` | provenance record path |

**Change a value:** say it ("switch scout to auto") - the agent edits the JSON, validates with a parser, and confirms. **Per-project override:** `<project>/.agents/scout.config.json` (partial keys OK; project > skill > built-in defaults).

## 🛡️ Vetting Criteria

The agent **rejects** candidates with:

- 🚫 No LICENSE file anywhere
- 🚫 License outside the allowlist (GPL/AGPL/custom included)
- 🚫 Archived repo
- 🚫 Runtime mismatch (wrong stack, implied global installs)
- 🚫 Security red flags: `curl | sh`, baked-in secrets, exfiltration URLs, safety-rule overrides, scripts deleting outside the skill dir
- 🚫 Stale + bundled scripts

The agent **inspects**:

- ✅ SKILL.md / manifest end to end (the security read)
- ✅ Every bundled script, file by file
- ✅ LICENSE file (not README badges)
- ✅ Last commit + release cadence
- ✅ MCP-specific: transport (local vs remote), secrets surface, tool-count bloat

Full checklist: `skills/capability-scout/references/vetting.md`.

## 📤 Output Format

Gap report (always):

| # | Capability | Class | Verdict | Source | License | Notes |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | matched in inventory |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | vet green; propose -> approved |
| 3 | need DB access tool | mcp | write-custom | - | - | no vetted server fits |

Plus an install record appended to the lock file: name, class, source, ref (commit sha/tag), license, date, purpose.

## ❓ FAQ

**Q: How is this different from [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)?**
A: Those find *candidates*. Capability Scout adds the layers around them: capability extraction, local inventory dedupe, MCP/plugin routing, security read, install modes, and provenance. It delegates search to the same registries.

**Q: Can I turn off the approval step?**
A: Yes - `install_mode: "auto"` in `config.json`. Vet still runs; only the approval gate changes. `manual` disables installing entirely.

**Q: Does the skill work offline?**
A: No. Inventory and match are offline; search needs GitHub, skills.sh, and MCP registries.

**Q: Can I customize the registries and catalogs?**
A: Yes. Edit `skills/capability-scout/references/sources.md` (channels) and `config.json` (budget, license policy).

**Q: What if nothing fits?**
A: Verdict `write-custom`: the agent proposes a custom skill/plugin scope, or `nothing-fit` when the gap is task-specific.

## 📥 Install

Local to your project (recommended):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Or copy `skills/capability-scout/` into your project's skill root (`.agents/skills/`, `.claude/skills/`, or `.opencode/skills/`).

**Companion skills:** capability-scout is self-contained - Step 4 searches the registries directly, so neither companion is required. Keep [find-github-oss](https://github.com/retvil/find-github-oss) alongside for single-repo vetting without discovery; [find-skills](https://github.com/vercel-labs/skills) is superseded by the built-in search step.

## 🤝 Contributing

- Report bugs / feature requests via [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Contribute translations to `docs/README.<lang>.md` and `docs/CHANGELOG.<lang>.md`
- Suggest new registry channels or vetting gates

## 👤 Author & support

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 License

MIT