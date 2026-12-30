# 📜 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 Naprawione

- 📝 **Pełna retranslation pl/tr** - ciała README i CHANGELOG były angielskie przy przetłumaczonych nagłówkach; teraz pełny polski i turecki.
- 🇯🇵 **Fix ja FAQ** - usunięto 2 znaki zastępcze U+FFFD w README.ja.md.
- 🔗 **Fixy linków** - find-skills / find-github-oss linkowane w FAQ wszystkich 12 języków; switcher i linki względne w docs/ naprawione.

### ✨ Dodane

- 🤝 **Notatka o skill towarzyszących** w sekcji Install wszystkich README: find-skills zostaje zastąpiony wbudowanym krokiem wyszukiwania; find-github-oss zostaje obok do weryfikacji pojedynczego repo.

## 🎉 [0.1.0] - 2026-12-30

### ✨ Dodano

- 🧭 **Wydanie początkowe** - discovery umiejętności agenta, serwerów MCP i wtyczek napędzane możliwościami dla zadania.
- 🔍 **Przepływ w 7 krokach** - Extract, Inventory, Match, Search, Vet, Decide, Record, z TL;DR na górze.
- 🧩 **Router trzech klas** - skill (wiedza), MCP (dostęp do danych), plugin (zachowanie harnessa); każda luka kierowana do właściwego kanału rejestru.
- 📦 **Deduplikacja lokalnego inwentarza** - korzenie umiejętności projekt + użytkownik, wyposażone narzędzia MCP, wtyczki skanowane przed każdym wyszukiwaniem; pokryte możliwości kosztują zero zapytań.
- 🛡️ **Bramka przeglądu bezpieczeństwa** - end to end przegląd plików instrukcyjnych i dołączonych skryptów; kody powodów odrzucenia (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` z trybami instalacji** - `auto` / `propose` / `manual`, budżet wyszukiwań, allowlist licencji, okno aktywności, głębokość przeglądu bezpieczeństwa; nadpisanie poziomu projektu z walidacją JSON przy edycji.
- 📝 **Plik blokady pochodzenia** - `.agents/skills.lock.json` ze źródłem, ref, licencją, datą, przeznaczeniem i provenance dla każdej instalacji.
- 📈 **Seria uczenia się** - 5 kolejnych zaakceptowanych propozycji w trybie `propose` wyzwala jednorzędkową rekomendację przełączenia na `auto`.
- 🌍 **12 języków** - README i CHANGELOG przetłumaczone: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.