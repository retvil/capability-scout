# 📜 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 Behoben

- 📝 **Vollständige pl/tr-Neuübersetzung** - README- und CHANGELOG-Bodies waren Englisch bei übersetzten Headings; jetzt vollständig Polnisch und Türkisch.
- 🇯🇵 **ja-FAQ-Fix** - 2 U+FFFD-Ersatzzeichen in README.ja.md entfernt.
- 🔗 **Link-Fixes** - find-skills / find-github-oss in der FAQ aller 12 Sprachen verlinkt; docs/ switcher and relative Links behoben.

### ✨ Hinzugefügt

- 🤝 **Begleitskill-Hinweis** in der Install-Sektion aller READMEs: find-skills wird durch den eingebauten Suchschritt ersetzt; find-github-oss bleibt für Einzel-Repo-Vetting daneben.

## 🎉 [0.1.0] - 2026-12-30

### ✨ Neu

- 🧭 **Erstveröffentlichung** – fähkeitsgesteuerte Entdeckung von Agent-Skills, MCP-Servern und Plugins für eine Aufgabe.
- 🔍 **7-Schritte-Workflow** – Extract, Inventory, Match, Search, Vet, Decide, Record, mit einem TL;DR-Kurzfassung oben.
- 🧩 **Dreiklassen-Router** – Skill (Wissen), MCP (Datenzugang), Plugin (Harness-Verhalten), jede Lücke zum richtigen Register-Kanal geroutet.
- 📦 **Lokale Inventar-Entdopplung** – Projekt- + Benutzer-Skill-Roots, ausgerüstete MCP-Tools, Plugins werden vor jeder Suche gescannt; abgedeckte Fähigkeiten kosten null Abfragen.
- 🛡️ **Sicherheitsprüfgate** – End-zu-Ende-Prüfung der Instruktionsdateien und mitgelieferter Skripte; Ablehnungsgründe kodiert (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` mit Installationsmodi** – `auto` / `propose` / `manual`, Suchbudget, Lizenz-Allowlist, Aktivitätsgrenze, Tiefgrad der Sicherheitsanalyse; Projekt-Override mit JSON-Validierung bei der Änderung.
- 📝 **Herkunfts-Lock-Datei** – `.agents/skills.lock.json` mit Quelle, Referenz, Lizenz, Datum, Zweck und Herkunft pro Installation.
- 📈 **Lernstreak** – 5 aufeinanderfolgend akzeptierte Vorschläge im Modus `propose` lösen eine Einzeilen-Empfehlung zur Umstellung auf `auto` aus.
- 🌍 **12 Sprachen** – README und CHANGELOG übersetzt: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.
