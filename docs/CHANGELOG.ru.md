# 📜 История изменений

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 Исправлено

- 📝 **Полный ретранслейт pl/tr** - тела README и CHANGELOG были английскими при переведённых заголовках; теперь полный польский и турецкий.
- 🇯🇵 **Фикс ja FAQ** - убраны 2 символа U+FFFD в README.ja.md.
- 🔗 **Фикс ссылок** - find-skills / find-github-oss слинкованы в FAQ всех 12 языков; switcher и относительные ссылки в docs/ приведены в порядок.

### ✨ Добавлено

- 🤝 **Заметка о смежных скиллах** в секции Install всех README: find-skills перекрыт встроенным шагом поиска; find-github-oss остаётся соседом для vet одного репо.

## 🎉 [0.1.0] - 2026-12-30

### ✨ Добавлено

- 🧭 **Первый релиз** — capability-ориентированное обнаружение агентских скиллов, MCP-серверов и плагинов под задачу.
- 🔍 **Workflow из 7 шагов** — Извлечение, Инвентарь, Совпадение, Поиск, Проверка, Решение, Запись, с TL;DR в начале.
- 🧩 **Трёхклассный роутер** — skill (знания), MCP (доступ к данным), plugin (поведение harness); каждый пробел маршрутизируется в нужный канал реестра.
- 📦 **Дедупликация локального инвентаря** — корневые каталоги скиллов проекта и пользователя, подключённые MCP-инструменты и плагины сканируются до любого поиска; покрытые capabilities стоят ноль запросов.
- 🛡️ **Security-разбор как gate** — сквозной обзор инструкционных файлов и бандл-скриптов; коды причин отклонения (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` с режимами установки** — `auto` / `propose` / `manual`, бюджет поиска, лицензионный allowlist, окно активности, глубина security-разбора; project-level override с JSON-валидацией при правке.
- 📝 **Provenance-lock-файл** — `.agents/skills.lock.json` с источником, ref, лицензией, датой, целью и происхождением по каждой установке.
- 📈 **Серия обучения** — 5 подряд принятых предложений в режиме `propose` запускают однострочную рекомендацию переключиться на `auto`.
- 🌍 **12 языков** — README и CHANGELOG переведены: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.
