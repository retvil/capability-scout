# 📜 Журнал змін

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🎉 [0.1.0] - 2026-12-30

### ✨ Додано

- 🧭 **Перший реліз** — capability-орієнтоване виявлення агентських скилів, MCP-серверів та плагінів під задачу.
- 🔍 **Workflow із 7 кроків** — Видобування, Інвентар, Збіг, Пошук, Перевірка, Вирішення, Запис, із TL;DR на початку.
- 🧩 **Трикласний роутер** — skill (знання), MCP (доступ до даних), plugin (поведінка harness); кожен проміжок маршрутизується у потрібний канал реєстру.
- 📦 **Дедуплікація локального інвентаря** — кореневі каталоги скилів проекту та користувача, підключені MCP-інструменти та плагіни скануються до будь-якого пошуку; покриті capabilities кошують нуль запитів.
- 🛡️ **Security-розбір як gate** — прозорий огляд інструктивних файлів та бандл-скриптів; коди причин відхилення (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` із режимами встановлення** — `auto` / `propose` / `manual`, бюджет пошуку, ліцензійний allowlist, вікно активності, глибина security-розбору; project-level override із JSON-валідацією при редагуванні.
- 📝 **Provenance-lock-файл** — `.agents/skills.lock.json` із джерелом, ref, ліцензією, датою, метою та походженням для кожного встановлення.
- 📈 **Серія навчання** — 5 поспіль прийнятих пропозицій у режимі `propose` запускають однострочну рекомендацію переключитися на `auto`.
- 🌍 **12 мов** — README та CHANGELOG перекладені: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.
