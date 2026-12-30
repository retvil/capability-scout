# 📜 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🎉 [0.1.0] - 2026-12-30

### ✨ Ajouté

- 🧭 **Première release** – découverte de skills, serveurs MCP et plugins pour une tâche, pilotée par les capacités.
- 🔍 **Workflow en 7 étapes** – Extract, Inventory, Match, Search, Vet, Decide, Record, avec un résumé TL;DR en tête.
- 🧩 **Routeur à trois classes** – skill (connaissance), MCP (accès aux données), plugin (comportement du harness), chaque lacune routée vers le bon canal de registre.
- 📦 **Dédoublonnage de l'inventaire local** – racines de skills projet + utilisateur, outils MCP équipés, plugins scannés avant toute recherche ; les capacités couvertes coûtent zéro requête.
- 🛡️ **Porte de lecture de sécurité** – examen de bout en bout des fichiers d'instruction et des scripts inclus ; codes de motifs de rejet (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` avec modes d'installation** – `auto` / `propose` / `manual`, budget de recherche, liste de licences autorisées, fenêtre d'activité, profondeur de lecture de sécurité ; surcharge au niveau projet avec validation JSON à la modification.
- 📝 **Fichier de verrouillage de provenance** – `.agents/skills.lock.json` avec source, référence, licence, date, finalité et origine par installation.
- 📈 **Série d'apprentissage** – 5 propositions acceptées d'affilée en mode `propose` déclenchent une recommandation d'une ligne pour passer à `auto`.
- 🌍 **12 langues** – README et CHANGELOG traduits : ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.
