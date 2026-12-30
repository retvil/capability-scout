# 📜 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 Düzeltildi

- 📝 **Tam pl/tr yeniden çeviri** - README ve CHANGELOG gövdeleri yalnızca başlıkları çevrilen İngilizce idi; artık tam Lehçe ve Türkçe.
- 🇯🇵 **ja FAQ düzeltmesi** - README.ja.md içindeki 2 U+FFFD yer tutucu karakter kaldırıldı.
- 🔗 **Link düzeltmeleri** - find-skills / find-github-oss 12 dilin FAQ'ında linklendi; docs/ switcher ve göreli linkler çözüldü.

### ✨ Eklendi

- 🤝 **Eşlikçi skill notu** - tüm README'lerin Install bölümünde: find-skills yerleşik arama adımıyla ikame edildi; find-github-oss tekil repo vet'i için yanında kalır.

## 🎉 [0.1.0] - 2026-12-30

### ✨ Eklenenler

- 🧭 **İlk sürüm** - Bir görev için agent skill'leri, MCP sunucuları ve eklentilerin capability güdümlü keşfi.
- 🔍 **7 adımlı iş akışı** - Extract, Inventory, Match, Search, Vet, Decide, Record; başta TL;DR.
- 🧩 **Üç sınıflı router** - skill (bilgi), MCP (veri erişimi), plugin (harness davranışı); her boşluk doğru registry kanalına yönlendirilir.
- 📦 **Yerel envanter tekilleştirme** - proje + kullanıcı skill kökleri, donatılmış MCP araçları, eklentiler; herhangi bir aramadan önce taranır; karşılanmış capability'ler sıfır sorguya mal olur.
- 🛡️ **Güvenlik okuması kapısı** - Talimat dosyalarının ve paketlenmiş script'lerin baştan sona incelemesi; ret nedeni kodları (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **Kurulum modlu `config.json`** - `auto` / `propose` / `manual`, arama bütçesi, lisans allowlist'i, aktivite penceresi, güvenlik okuması derinliği; düzenlemede JSON doğrulamalı proje düzeyinde geçersiz kılma.
- 📝 **Provenance lock file** - `.agents/skills.lock.json`; her kurulum için kaynak, ref, lisans, tarih, amaç ve provenance.
- 📈 **Öğrenme serisi** - `propose` modunda art arda 5 kabul edilen öneri, `auto`'ya geçiş için tek satırlık bir öneri tetikler.
- 🌍 **12 dil** - README ve CHANGELOG çevrildi: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.