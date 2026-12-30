# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Агентский скилл, который находит, проверяет и устанавливает подходящие скиллы, MCP-серверы и плагины под задачу — с дедупликацией локального инвентаря, security-разбором каждого кандидата и записью provenance.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Что делает

- 🔍 **Извлечение capabilities:** разлагает задачу на 3-6 capability-заявлений («нужно <глагол> <объект>»), а не на ключевые слова — поэтому поиск совпадает с тем, что агент должен *делать*, а не с тем, что он должен *говорить*.
- 📦 **Локальный инвентарь и дедупликация:** сначала сканирует корневые каталоги скиллов проекта и пользователя, подключённые MCP-инструменты и плагины. Capability, уже покрытая локально, никогда не стоит поиска.
- 🧩 **Три класса инструментов, один роутер:** скиллы (знания/процедуры), MCP-серверы (доступ к данным/системам), плагины (поведение harness) — каждый пробел маршрутизируется в нужный канал.
- 🛡️ **Security-разбор:** инструкционные файлы каждого кандидата читаются от начала до конца, а бандл-скрипты проходят ревью — скилл это исполняемый файл инструкций для промпта, то есть поверхность атаки.
- ⚙️ **Конфигурируемые режимы установки:** `auto` / `propose` / `manual` через `config.json`, с переопределением на проект. Меняется естественным языком; агент правит и валидирует JSON.
- 📝 **Provenance-lock-файл:** каждая установка фиксируется с источником, ref (commit sha/тег), лицензией, датой и покрываемым capability — машиночитаемый, пригодный для diff, переиспользуемый в следующем прогоне.
- 📈 **Обучение:** в режиме `propose` пять подряд принятых предложений выдают однострочную рекомендацию переключиться на `auto`.

## 🚀 Как пользоваться

Установите скилл, затем попросите агента:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

Агент выполнит:
1. Извлечёт capabilities из задачи.
2. Сформирует инвентарь локальных скиллов, MCP-инструментов и плагинов.
3. Совпадёт — покрытые capabilities закончены, ноль поисков.
4. Поиск по пробелам только в реестрах (с бюджетом).
5. Проверит: лицензия, активность, рантайм, security-разбор.
6. Решит по `install_mode` (HARD STOP в `propose`).
7. Запишет всё в lock-файл + отчёт.

## 🗺️ Workflow

| Шаг | Название | Что происходит |
|---|---|---|
| 0 | Конфиг | загрузка `config.json`, слияние с project override |
| 1 | Извлечение | задача -> 3-6 capability-заявлений |
| 2 | Инвентарь | корневые каталоги скиллов проекта/пользователя + MCP-инструменты + плагины |
| 3 | Совпадение | capability -> установленный инструмент (выигрывает самый дешёвый путь) |
| 4 | Поиск | только пробелы; skills.sh, GitHub, MCP-реестры, маркетплейсы |
| 5 | Проверка | лицензия / активность / рантайм / security-разбор |
| 6 | Решение | use \| install (режим) \| write-custom \| nothing-fit |
| 7 | Запись | append в lock-файл + отчёт о пробелах |

## ⚙️ Конфигурация

`skills/capability-scout/config.json` поставляется со скиллом:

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

| Ключ | Значение по умолчанию | Смысл |
|---|---|---|
| `install_mode` | `propose` | `auto` = установка после зелёного vet; `propose` = отчёт и ожидание; `manual` = только отчёт |
| `max_searches_per_capability` | `2` | бюджет поиска на пробел |
| `license_allowlist` | MIT/Apache/BSD | SPDX-идентификаторы, проходящие Gate 1 |
| `activity_months` | `12` | максимальный возраст последнего коммита |
| `security_read` | `full` | `full` = построчное ревью скриптов; `quick` = SKILL.md + список |
| `lock_file` | `.agents/skills.lock.json` | путь к записи provenance |

**Изменение значения:** скажите это («перевести scout в auto») — агент правит JSON, валидирует парсером и подтверждает. **Project override:** `<project>/.agents/scout.config.json` (допустимы частичные ключи; проект > скилл > встроенные значения по умолчанию).

## 🛡️ Критерии проверки

Агент **отклоняет** кандидатов, у которых:

- 🚫 Нигде нет файла LICENSE
- 🚫 Лицензия вне allowlist (включая GPL/AGPL/custom)
- 🚫 Архивированный репозиторий
- 🚫 Несовпадение рантайма (не тот стек, подразумеваемые глобальные установки)
- 🚫 Security-красные флаги: `curl | sh`, вшитые секреты, exfiltration-URL, переопределения safety-правил, скри��ты, удаляющие файлы за пределами каталога скилла
- 🚫 Устаревание + бандл-скрипты

Агент **инспектирует**:

- ✅ SKILL.md / манифест от начала до конца (security-разбор)
- ✅ Каждый бандл-скрипт, файл за файлом
- ✅ Файл LICENSE (не бейджи в README)
- ✅ Последний коммит + периодичность релизов
- ✅ Специфично для MCP: транспорт (локальный vs удалённый), поверхность секретов, раздувание количества инструментов

Полный чек-лист: `skills/capability-scout/references/vetting.md`.

## 📤 Формат вывода

Отчёт о пробелах (всегда):

| # | Capability | Класс | Вердикт | Источник | Лицензия | Примечания |
|---|---|---|---|---|---|---|
| 1 | нужно JWT auth patterns | skill | covered | local: python-pro | - | совпало в инвентаре |
| 2 | нужно руководство по Redis | skill | install | github.com/owner/repo | MIT | vet зелёный; propose -> approved |
| 3 | нужен инструмент доступа к БД | mcp | write-custom | - | - | подходящего проверенного сервера нет |

Плюс запись об установке, добавляемая в lock-файл: имя, класс, источник, ref (commit sha/тег), лицензия, дата, цель.

## ❓ FAQ

**В: Чем это отличается от [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)?**
О: Они находят *кандидатов*. Capability Scout добавляет слои вокруг них: извлечение capabilities, дедупликация локального инвентаря, роутинг MCP/плагинов, security-разбор, режимы установки и provenance. Поиск делегируется тем же реестрам.

**В: Можно ли отключить этап согласования?**
О: Да — `install_mode: "auto"` в `config.json`. Vet по-прежнему выполняется; меняется только gate согласования. `manual` полностью отключает установку.

**В: Работает ли скилл оффлайн?**
О: Нет. Инвентарь и совпадение — оффлайн; поиск требует GitHub, skills.sh и MCP-реестров.

**В: Можно ли настроить реестры и каталоги?**
О: Да. Правьте `skills/capability-scout/references/sources.md` (каналы) и `config.json` (бюджет, лицензионная политика).

**В: Что если ничего не подходит?**
О: Вердикт `write-custom`: агент предлагает scope кастомного скилла/плагина, или `nothing-fit`, если пробел специфичен для задачи.

## 📥 Установка

Локально для вашего проекта (рекомендуется):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Или скопируйте `skills/capability-scout/` в корневой каталог скиллов вашего проекта (`.agents/skills/`, `.claude/skills/` или `.opencode/skills/`).

**Смежные скиллы:** capability-scout автономен - Шаг 4 ищет в реестрах напрямую, поэтому ни один смежный не обязателен. Держи [find-github-oss](https://github.com/retvil/find-github-oss) рядом, если нужен vet одного репо без discovery; [find-skills](https://github.com/vercel-labs/skills) перекрыт встроенным шагом поиска.

## 🤝 Вклад

- Сообщайте об ошибках / предлагайте фичи через [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Вносите переводы в `docs/README.<lang>.md` и `docs/CHANGELOG.<lang>.md`
- Предлагайте новые каналы реестров или gate проверки

## 👤 Автор и поддержка

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Криптовалюты:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Лицензия

MIT
