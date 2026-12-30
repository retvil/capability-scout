# 📜 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 Түзетілді

- 📝 **pl/tr толық қайта аудармасы** - README мен CHANGELOG денелері аударылған тақырыптармен бірге ағылшынша еді; енді толық поляқ және түрік.
- 🇯🇵 **ja FAQ түзетімі** - README.ja.md-дегі 2 U+FFFD алмастыру таңбасы алынды.
- 🔗 **Сілтеме түзетімдері** - find-skills / find-github-oss 12 тілдің FAQ-інде сілтемеге айнды; docs/ switcher мен қатысты сілтемелер реттелді.

### ✨ Қосылды

- 🤝 **Қосымша скиллдар жазбасы** - барлық README-нің Install бөлімінде: find-skills кірістірілді іздеу қадамына енді; find-github-oss бір репозиторийді тексеруге қатар қалады.

## 🎉 [0.1.0] - 2026-12-30

### ✨ Қосылды

- 🧭 **Тұңғғыш релиз** - тапсырма үшін агент скиллдері, MCP серверлері және плагиндердің қабілет-негізіндегі ашылуы.
- 🔍 **7 қадамдық workflow** - Extract, Inventory, Match, Search, Vet, Decide, Record, басында TL;DR-мен.
- 🧩 **Үш класты маршрутизатор** - скилл (білім), MCP (дерекше қолжетімділік), плагин (harness мінез-құлықы), әр олирлік дұрыс реестр арнасына бағытталады.
- 📦 **Жергілікті инвентарь дедупликациясы** - жоба + пайдаланушы скилл түбірлері, жабдықталған MCP құралдар, плагиндер кез келген іздеуден бұрын сканерленеді; қамтылған қабілеттер нөл сұрау тұрады.
- 🛡️ **Security-оқылу қапқасы** - нұсқаулық файлдар мен пакеттелген скрипттердің басынан аяғына дейін қарауы; қашару себеп kodтары (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **Орнату режимдері бар `config.json`** - `auto` / `propose` / `manual`, іздеу бюджеті, лицензия allowlist, белсенділік терезесі, security-оқылу тереңдігі; JSON-валидациямен жоба деңгейіндегі override.
- 📝 **Provenance lock-файл** - `.agents/skills.lock.json` әр орнатура үшін source, ref, license, date, purpose және origin-мен.
- 📈 **Оқыту тізбегі** - `propose` режимінде қатарынан 5 қабылданған ұсыныс `auto`-ға көшу ұсынысын береді.
- 🌍 **12 тіл** - README және CHANGELOG аударылды: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.