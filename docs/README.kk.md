# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Тапсырманы шешуге лайық скиллдерді, MCP серверлерді және плагиндерді табатын, тексеретін және орнататын агент скиллі - жергілікті инвентарь дедупликациясы, әр үміткердің security-оқылуы және provenance жазбаларымен.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Не істейді

- 🔍 **Қабілеттерді ану:** тапсырманы 3-6 қабілет тұжырымына бөледеді («<зат есім> <的对象> қажет»), кілт сөздерге емес - іздеу агент не *істеуі* керек дегенге сәйкес келеді.
- 📦 **Жергілікті инвентарь және дедупликация:** алдымен жоба + пайдаланушы скилл түбірлерін, жабдықталған MCP құралдарын және плагиндерді сканерлейді. Жергілікті қамтылған қабілет үшін іздеу шығындалмайды.
- 🧩 **Үш құрал класы, бір маршрутизатор:** скиллдер (білім/процедура), MCP серверлер (дерекше/жүйе қолжетімділігі), плагиндер (harness мінез-құлықы) - әр олирлік арнаға бағытталады.
- 🛡️ **Security-оқылу:** әр үміткердің нұсқаулық файлдары басынан аяғына дейін оқылады, пакеттелген скрипттер қаралады - скилл атқарылатын промпт-нұсқаулық файл, яғни шабуыл беті.
- ⚙️ **Бапталатын орнату режимдері:** `config.json` арқылы `auto` / `propose` / `manual`, жоба деңгейіндегі override. Табиғы тілмен өзгертеді; агент JSON-ды валидациялайды.
- 📝 **Provenance lock-файл:** әр орнату көзді, ref-ті (commit sha/tag), лицензияны, күнді және қамтитын қабілетті жазылады - машиналық оқитын, diff-ке ыңғайлы.
- 📈 **Оқыту:** `propose` режимінде қатарынан бес қабылданған ұсыныс `auto`-ға көшуге бір жолдық ұсыныс береді.

## 🚀 Қалай қолдану

Скиллді орнатыңыз, сосын агенттен сұраңыз:

```
"RAG pipeline құру үшін скиллдер/құралдар/плагиндер тап"
"<тапсырма> үшін қандай қабілеттер қажет?"
"Менде Telegram боттар үшін скилл бар ма?"
"Осы жобаның құралдар қамтылуын scout et"
```

Агент мынаны істейді:
1. Тапсырманың қабілеттерін анықтайды.
2. Жергілікті скиллдерді, MCP құралдарын және плагиндерді инвентарьлайды.
3. Сәйкестендіреді - қамтылған қабілеттер дайын, нөл іздеу.
4. Тек олирліктер үшін реестрлерден іздейді (бюджетпен).
5. Тексереді: лицензия, белсенділік, runtime, security-оқылу.
6. `install_mode` бойынша шешеді (`propose`-та HARD STOP).
7. Бәрін lock-файлға + есепке жазады.

## 🗺️ Workflow

| Қадам | Атауы | Не болады |
|---|---|---|
| 0 | Config | `config.json` жүктеледі, жоба override-ы қосылады |
| 1 | Extract | тапсырма -> 3-6 қабілет тұжырымы |
| 2 | Inventory | жоба/пайдаланушы скилл түбірлері + MCP құралдар + плагиндер |
| 3 | Match | қабілет -> орнатылған құрал (ең арзан жол жеңеді) |
| 4 | Search | тек олирліктер; skills.sh, GitHub, MCP реестрлері, маркетплейстер |
| 5 | Vet | лицензия / белсенділік / runtime / security-оқылу |
| 6 | Decide | use \| install (mode) \| write-custom \| nothing-fit |
| 7 | Record | lock-файл қосылымы + олирлік есебі |

## ⚙️ Configuration

`skills/capability-scout/config.json` скиллмен бірге жеткізіледі:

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

| Кілт | Әдепкі | Мәні |
|---|---|---|
| `install_mode` | `propose` | `auto` = жасыл vet-тен кейін орнату; `propose` = есеп, сосын күту; `manual` = тек есеп |
| `max_searches_per_capability` | `2` | олирлікке іздеу бюджеті |
| `license_allowlist` | MIT/Apache/BSD | Gate 1-ден өтетін SPDX id-лер |
| `activity_months` | `12` | соңғы commit-тің макс. жасы |
| `security_read` | `full` | `full` = скрипттерді жол деңгейінде қарау; `quick` = SKILL.md + тізім |
| `lock_file` | `.agents/skills.lock.json` | provenance жазба жолы |

**Мәнді өзгерту:** тілмен айтасыз («scout-ты auto-ға қой») - агент JSON-ды түзетеді, парсермен валидациялайды және растайды. **Жоба деңгейіндегі override:** `<project>/.agents/scout.config.json` (ішінара кілттер рұқсат; жоба > скилл > әдепкі мәндер).

## 🛡️ Vetting критерийлері

Агент үміткерлерді мынаумен **қашарғады**:

- 🚫 Кез келген жерде LICENSE файлы жоқ
- 🚫 Allowlist-тан тыс лицензия (GPL/AGPL/қосымша қоса)
- 🚫 Архивтелген репо
- 🚫 Runtime сәйкессіздігі (дұрыс емес стек, global орнатулар)
- 🚫 Security қызыл тулар: `curl | sh`, пісірілген құпиясөздер, exfiltration URL-дер, қауіпсіздік ережелерін басу, скилл класынан тыс жойатын скрипттер
- 🚫 Eskirген + пакеттелген скрипттер

Агент мынаны **тексереді**:

- ✅ SKILL.md / манифест басынан аяғына дейін (security-оқылу)
- ✅ Әр пакеттелген скрипт, файл-файлмен
- ✅ LICENSE файлы (README белгілері емес)
- ✅ Соңғы commit + релиз қарқыны
- ✅ MCP-спецификалық: транспорт (локал vs қашық), құпиясөздер беті, tool-count ісіну

Толық тізім: `skills/capability-scout/references/vetting.md`.

## 📤 Output форматы

Олирлік есебі (әрқашан):

| # | Қабілет | Клаcb | Үкім | Көз | Лицензия | Жазбалар |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | инвентарьде сәйкесті |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | vet жасыл; propose -> мақұлданиды |
| 3 | need DB access tool | mcp | write-custom | - | - | лайық сервер табылмады |

Үстелге lock-файлға қосылатын орнату жазбасы: name, class, source, ref (commit sha/tag), license, күн, purpose.

## ❓ FAQ

**Q: Бұл [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)-тен несімен бөлек?**
A: Олар *үміткерлерді* табады. Capability Scout олардың айналасындағы қабаттарды қосады: қабілеттерді ану, жергілікті инвентарь дедупликациясы, MCP/plugin маршрутизациясы, security-оқылу, орнату режимдері және provenance. Іздеуді сол реестрлерге тапсырады.

**Q: Растау қадамын өшіруге бола ма?**
A: Иә - `config.json`-да `install_mode: "auto"`. Vet әлі де жүреді; тек approval қапқасы өзгереді. `manual` орнатуды мүлдем өшіреді.

**Q: Скилл офлайн жұмыс істей ме?**
A: Жоқ. Инвентарь және match офлайн; іздеу үшін GitHub, skills.sh және MCP реестрлері керек.

**Q: Реестрлер мен каталогтарды теңшеуге бола ма?**
A: Иә. `skills/capability-scout/references/sources.md` (арналар) және `config.json` (бюджет, лицензия саясаты) түзетіледі.

**Q: Ештеңе сәйкес келмесе не болады?**
A: Үкім `write-custom`: агент бейімделген скилл/плагин көлемін ұсынады, немесе олирлік тапсырмаға тән болғанда `nothing-fit`.

## 📥 Install

Жобаңызға жергілікті (ұсынылады):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Немесе `skills/capability-scout/` жүйесін жоба скилл түбіріне көшіріңіз (`.agents/skills/`, `.claude/skills/` немесе `.opencode/skills/`).

**Қосымша скиллдар:** capability-scout тәуелсіз - 4-қадам тізімдіктерден тікелей іздейді, сондықтан қосымшаның біреуі міндетті емес. Discovery-сіз бір репозиторийді ғана тексеру керек болса, [find-github-oss](https://github.com/retvil/find-github-oss) қатар ұстаңыз; [find-skills](https://github.com/vercel-labs/skills) кірістірілді іздеу қадамына енгізілді.

## 🤝 Contributing

- Бugs / ұсыныстар: [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Аудармалар: `docs/README.<lang>.md` және `docs/CHANGELOG.<lang>.md`
- Жаңа реестр арналары немесе vetting қапқалары ұсыныңыз

## 👤 Автор және қолдау

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 License

MIT