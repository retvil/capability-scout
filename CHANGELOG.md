# 📜 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 Fixed

- 📝 **Full pl/tr retranslation** - README and CHANGELOG bodies were English with only headings translated; now complete Polish and Turkish.
- 🇯🇵 **ja FAQ fix** - removed 2 U+FFFD replacement characters in README.ja.md.
- 🔗 **Link fixes** - find-skills / find-github-oss linkified in the FAQ across all 12 languages; docs/ switcher and relative links resolved.

### ✨ Added

- 🤝 **Companion-skills note** in the Install section of all READMEs: find-skills is superseded by the built-in search step; find-github-oss stays alongside for single-repo vetting.

## 🎉 [0.1.0] - 2026-12-30

### ✨ Added

- 🧭 **Initial release** - capability-driven discovery of agent skills, MCP servers, and plugins for a task.
- 🔍 **7-step workflow** - Extract, Inventory, Match, Search, Vet, Decide, Record, with a TL;DR up top.
- 🧩 **Three-class router** - skill (knowledge), MCP (data access), plugin (harness behavior), each gap routed to the right registry channel.
- 📦 **Local inventory dedupe** - project + user skill roots, equipped MCP tools, plugins scanned before any search; covered capabilities cost zero queries.
- 🛡️ **Security read gate** - end-to-end review of instruction files and bundled scripts; reject reasons codes (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` with install modes** - `auto` / `propose` / `manual`, search budget, license allowlist, activity window, security-read depth; project-level override with JSON validation on edit.
- 📝 **Provenance lock file** - `.agents/skills.lock.json` with source, ref, license, date, purpose, and origin per install.
- 📈 **Learning streak** - 5 consecutive accepted proposals in `propose` mode trigger a one-line switch-to-`auto` recommendation.
- 🌍 **12 languages** - README and CHANGELOG translated: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.