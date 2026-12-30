# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Агентський скил, який знаходить, перевіряє та встановлює потрібні скили, MCP-сервери та плагіни під задачу — з дедуплікацією локального інвентарю, security-розбором кожного кандидата та записом provenance.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Що він робить

- 🔍 **Видобування capability:** розбиває задачу на 3–6 capability-заявлень («потрібно <дієслово> <об'єкт>»), а не ключові слова — тому пошук відповідає тому, що агент має *робити*, а не тому, що він має *говорити*.
- 📦 **Локальний інвентар та дедуплікація:** спершу сканує кореневі каталоги скилів проекту та користувача, підключені MCP-інструменти та плагіни. Capability, яку вже покрито локально, ніколи не коштує пошуку.
- 🧩 **Три класи інструментів, один роутер:** скили (знання/процедури), MCP-сервери (доступ до даних/систем), плагіни (поведінка harness) — кожен проміжок маршрутизується у потрібний канал.
- 🛡️ **Security-розбір:** інструктивні файли кожного кандидата читаються від початку до кінця, а бандл-скрипти проходять ревью — скил це виконуваний файл інструкцій для промпту, тобто поверхня атаки.
- ⚙️ **Налаштовувані режими встановлення:** `auto` / `propose` / `manual` через `config.json`, з перевизначенням на проект. Змінюється природною мовою; агент редагує та JSON-валідує.
- 📝 **Provenance-lock-файл:** кожне встановлення фіксується з джерелом, ref (commit sha/тег), ліцензією, датою та покриваною capability — машиночитаний, придатний для diff, перевикористовуваний у наступному прогоні.
- 📈 **Навчання:** у режимі `propose` п'ять поспіль прийнятих пропозицій дають однострочну рекомендацію переключитися на `auto`.

## 🚀 Як користуватися

Встановіть скил, потім попросіть агента:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

Агент виконає:
1. Видобуде capabilities із задачі.
2. Зформує інвентар локальних скилів, MCP-інструментів та плагінів.
3. Збіг — покриті capabilities виконано, нуль пошуків.
4. Пошук по проміжках лише в реєстрах (з бюджетом).
5. Перевірить: ліцензія, активність, рантайм, security-розбір.
6. Вирішить за `install_mode` (HARD STOP у `propose`).
7. Запише все у lock-файл + звіт.

## 🗺️ Workflow

| Крок | Назва | Що відбувається |
|---|---|---|
| 0 | Конфіг | завантаження `config.json`, злиття з project override |
| 1 | Видобування | задача -> 3–6 capability-заявлень |
| 2 | Інвентар | кореневі каталоги скилів проекту/користувача + MCP-інструменти + плагіни |
| 3 | Збіг | capability -> встановлений інструмент (виграє найдешевший шлях) |
| 4 | Пошук | лише проміжки; skills.sh, GitHub, MCP-реєстри, маркетплейси |
| 5 | Перевірка | ліцензія / активність / рантайм / security-розбір |
| 6 | Вирішення | use \| install (режим) \| write-custom \| nothing-fit |
| 7 | Запис | append у lock-файл + звіт про проміжки |

## ⚙️ Конфігурація

`skills/capability-scout/config.json` постачається зі скилом:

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

| Ключ | Значення за замовчуванням | Зміст |
|---|---|---|
| `install_mode` | `propose` | `auto` = встановлення після зеленого vet; `propose` = звіт і очікування; `manual` = лише звіт |
| `max_searches_per_capability` | `2` | бюджет пошуку на проміжок |
| `license_allowlist` | MIT/Apache/BSD | SPDX-ідентифікатори, що проходять Gate 1 |
| `activity_months` | `12` | максимальний вік останнього коміта |
| `security_read` | `full` | `full` = посторочне ревью скриптів; `quick` = SKILL.md + перелік |
| `lock_file` | `.agents/skills.lock.json` | шлях до запису provenance |

**Зміна значення:** скажіть це («перевести scout в auto») — агент редагує JSON, валідує парсером і підтверджує. **Project override:** `<project>/.agents/scout.config.json` (можливі часткові ключі; проект > скил > вбудовані значення за замовчуванням).

## 🛡️ Критерії перевірки

Агент **відхиляє** кандидатів, у яких:

- 🚫 Немає файла LICENSE десь
- 🚫 Ліцензія поза allowlist (включно з GPL/AGPL/custom)
- 🚫 Архівований репозиторій
- 🚫 Несумісність рантайму (не той стек, імпліцитні глобальні встановлення)
- 🚫 Security-червоні прапорці: `curl | sh`, вшиті секрети, exfiltration-URL, перевизначення safety-правил, скрипти, що видаляють файли за межами каталогу скила
- 🚫 Застарілість + бандл-скрипти

Агент **інспектує**:

- ✅ SKILL.md / маніфест від початку до кінця (security-розбір)
- ✅ Кожен бандл-скрипт, файл за файлом
- ✅ Файл LICENSE (не бейджі в README)
- ✅ Останній комінт + частотність релизів
- ✅ Специфічне для MCP: транспорт (локальний vs віддалений), поверхня секретів, роздування кількості інструментів

Повний чек-лист: `skills/capability-scout/references/vetting.md`.

## 📤 Формат виходу

Звіт про проміжки (завжди):

| # | Capability | Клас | Вирок | Джерело | Ліцензія | Нотатки |
|---|---|---|---|---|---|---|
| 1 | потрібні JWT auth patterns | skill | covered | local: python-pro | - | збіг у інвентарі |
| 2 | потрібні рекомендації щодо Redis | skill | install | github.com/owner/repo | MIT | vet зелений; propose -> approved |
| 3 | потрібен інструмент доступу до БД | mcp | write-custom | - | - | підходящого перевіреного сервера немає |

Плюс запис про встановлення, що додається у lock-файл: назва, клас, джерело, ref (commit sha/тег), ліцензія, дата, мета.

## ❓ FAQ

**П: Чим це відрізняється від [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)?**
В: Вони знаходять *кандидатів*. Capability Scout додає шари навколо них: видобування capabilities, дедуплікація локального інвентарю, роутинг MCP/плагінів, security-розбір, режими встановлення та provenance. Пошук делегується тим самим реєстрам.

**П: Можна вимкнути крок затвердження?**
В: Так — `install_mode: "auto"` у `config.json`. Vet все одно виконується; змінюється лише gate затвердження. `manual` повністю вимикає встановлення.

**П: Чи працює скил офлайн?**
В: Ні. Інвентар та збіг — офлайн; пошук потребує GitHub, skills.sh та MCP-реєстрів.

**П: Чи можна налаштувати реєстри та каталоги?**
В: Так. Редагуйте `skills/capability-scout/references/sources.md` (канали) та `config.json` (бюджет, ліцензійна політика).

**П: Що якщо нічого не підходить?**
В: Вирок `write-custom`: агент пропонує scope кастомного скила/плагіна, або `nothing-fit`, якщо проміжок специфічний для задачі.

## 📥 Встановлення

Локально для вашого проекту (рекомендується):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Або скопіюйте `skills/capability-scout/` у кореневий каталог скилів вашого проекту (`.agents/skills/`, `.claude/skills/` або `.opencode/skills/`).

**Сусідні скіли:** capability-scout автономний - Крок 4 шукає в реєстрах напряму, тому жоден сусідній не обов'язковий. Тримай [find-github-oss](https://github.com/retvil/find-github-oss) поруч, якщо потрібен vet одного репо без discovery; [find-skills](https://github.com/vercel-labs/skills) перекритий вбудованим кроком пошуку.

## 🤝 Участь

- Повідомляйте про баги / пропонуйте фичі через [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Внесіть переклади у `docs/README.<lang>.md` та `docs/CHANGELOG.<lang>.md`
- Пропонуйте нові канали реєстрів або gate перевірки

## 👤 Автор та підтримка

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Криптовалюти:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Ліцензія

MIT
