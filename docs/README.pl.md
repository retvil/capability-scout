# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Skill agenta, który znajduje, weryfikuje i instaluje właściwe umiejętności, serwery MCP i wtyczki dla zadania - z deduplikacją lokalnej inwentaryzacji, przeglądem bezpieczeństwa każdego kandydata i zapisem pochodzenia.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Co robi

- 🔍 **Ekstrakcja możliwości:** dekomponuje zadanie na 3-6 stwierdzeń możliwości ("need to <verb> <object>"), a nie słów kluczowych - więc wyszukiwanie dopasowuje to, co agent musi *robić*, a nie to, co musi *powiedzieć*.
- 📦 **Lokalna inwentaryzacja i deduplikacja:** najpierw skanuje korzenie umiejętności projektu + użytkownika, wyposażone narzędzia MCP i wtyczki. Możliwość już pokryta lokalnie nigdy nie kosztuje wyszukiwania.
- 🧩 **Trzy klasy narzędzi, jeden router:** umiejętności (wiedza/procedura), serwery MCP (dostęp do danych/systemu), wtyczki (zachowanie harnessa) - każda luka jest kierowana do właściwego kanału.
- 🛡️ **Przegląd bezpieczeństwa:** pliki instrukcyjne każdego kandydata są czytane end to end, a dołączone skrypty przeglądane - umiejętność to wykonywalny plik instrukcji promptu, czyli powierzchnia ataku.
- ⚙️ **Konfigurowalne tryby instalacji:** `auto` / `propose` / `manual` przez `config.json`, z nadpisaniem per projekt. Zmień naturalnym językiem; agent edytuje JSON i waliduje go parserem.
- 📝 **Plik blokady pochodzenia:** każda instalacja zapisana ze źródłem, ref (commit sha/tag), licencją, datą i możliwością, której dotyczy - czytelny maszynowo, przyjazny dla diff, używany ponownie przy kolejnym uruchomieniu.
- 📈 **Uczenie się:** w trybie `propose` pięć kolejnych zaakceptowanych propozycji wyzwala jednorzędkową rekomendację przełączenia na `auto`.

## 🚀 Jak używać

Zainstaluj skill, a potem zapytaj swojego agenta:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

Agent wykona:
1. Wyekstrahuje możliwości z zadania.
2. Sporządzi inwentarz lokalnych umiejętności, narzędzi MCP i wtyczek.
3. Dopasuje - pokryte możliwości są gotowe, zero wyszukiwań.
4. Prześuka rejestrów wyłącznie po luki (z budżetem).
5. Zweryfikuje: licencja, aktywność, runtime, przegląd bezpieczeństwa.
6. Podejmie decyzję zgodnie z `install_mode` (HARD STOP w `propose`).
7. Zapisze wszystko w pliku blokady + raporcie.

## 🗺️ Przepływ pracy

| Krok | Nazwa | Co się dzieje |
|---|---|---|
| 0 | Konfiguracja | wczytanie `config.json`, scalenie nadpisania projektu |
| 1 | Ekstrakcja | zadanie -> 3-6 stwierdzeń możliwości |
| 2 | Inwentarz | korzenie umiejętności projekt/użytkownik + narzędzia MCP + wtyczki |
| 3 | Dopasowanie | możliwość -> zainstalowane narzędzie (wygrywa najtańsza ścieżka) |
| 4 | Wyszukiwanie | tylko luki; skills.sh, GitHub, rejestry MCP, marketplace'y |
| 5 | Weryfikacja | licencja / aktywność / runtime / przegląd bezpieczeństwa |
| 6 | Decyzja | use \| install (tryb) \| write-custom \| nothing-fit |
| 7 | Zapis | dopisanie do pliku blokady + raport luk |

## ⚙️ Konfiguracja

`skills/capability-scout/config.json` dostarcza się razem ze skill:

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

| Klucz | Domyślnie | Znaczenie |
|---|---|---|
| `install_mode` | `propose` | `auto` = instalacja po zielonej weryfikacji; `propose` = raport, potem czekanie; `manual` = tylko raport |
| `max_searches_per_capability` | `2` | budżet wyszukiwań na lukę |
| `license_allowlist` | MIT/Apache/BSD | identyfikatory SPDX przechodzące Bramkę 1 |
| `activity_months` | `12` | maks. wiek ostatniego commita |
| `security_read` | `full` | `full` = przegląd skryptów na poziomie linii; `quick` = SKILL.md + listing |
| `lock_file` | `.agents/skills.lock.json` | ścieżka zapisu pochodzenia |

**Zmiana wartości:** powiedz słownie ("przełącz scout na auto") - agent edytuje JSON, waliduje parserem i potwierdza. **Nadpisanie per projekt:** `<project>/.agents/scout.config.json` (częściowe klucze OK; projekt > skill > wbudowane wartości domyślne).

## 🛡️ Kryteria weryfikacji

Agent **odrzuca** kandydatów, gdy:

- 🚫 Brak pliku LICENSE nigdzie
- 🚫 Licencja poza allowlistą (w tym GPL/AGPL/własna)
- 🚫 Zarchiwizowane repo
- 🚫 Niezgodność runtime (zły stack, sugerowane globalne instalacje)
- 🚫 Czerwone flagi bezpieczeństwa: `curl | sh`, wplecione sekrety, URL-e do exfiltracji, nadpisywanie reguł bezpieczeństwa, skrypty usuwające pliki poza katalogiem skilla
- 🚫 Zapomniany + dołączone skrypty

Agent **sprawdza**:

- ✅ SKILL.md / manifest end to end (przegląd bezpieczeństwa)
- ✅ Każdy dołączony skrypt, plik po pliku
- ✅ Plik LICENSE (nie badge'e w README)
- ✅ Ostatni commit + częstotliwość wydań
- ✅ Specyficzne dla MCP: transport (lokalny vs zdalny), powierzchnia sekretów, rozdmuch liczby narzędzi

Pełna checklista: `skills/capability-scout/references/vetting.md`.

## 📤 Format wyjścia

Raport luk (zawsze):

| # | Możliwość | Klasa | Werdykt | Źródło | Licencja | Notatki |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | dopasowane w inwentarzu |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | weryfikacja zielona; propose -> zatwierdzone |
| 3 | need DB access tool | mcp | write-custom | - | - | żaden zweryfikowany serwer nie pasuje |

Plus zapis instalacji dopisywany do pliku blokady: nazwa, klasa, źródło, ref (commit sha/tag), licencja, data, przeznaczenie.

## ❓ Często zadawane pytania

**P: Na czym to różni się od [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)?**
O: One znajdują *kandydatów*. Capability Scout dokłada warstwy wokół nich: ekstrakcję możliwości, deduplikację lokalnego inwentarza, routing MCP/wtyczek, przegląd bezpieczeństwa, tryby instalacji i pochodzenie. Wyszukiwanie deleguje do tych samych rejestrów.

**P: Czy mogę wyłączyć krok zatwierdzania?**
O: Tak - `install_mode: "auto"` w `config.json`. Weryfikacja dalej działa; zmienia się tylko bramka zatwierdzenia. `manual` wyłącza instalowanie całkowicie.

**P: Czy skill działa offline?**
O: Nie. Inwentarz i dopasowanie działają offline; wyszukiwanie wymaga GitHuba, skills.sh i rejestrów MCP.

**P: Czy mogę dostosować rejestry i katalogi?**
O: Tak. Edytuj `skills/capability-scout/references/sources.md` (kanały) i `config.json` (budżet, polityka licencji).

**P: Co, gdy nic nie pasuje?**
O: Werdykt `write-custom`: agent proponuje własny zakres skilla/wtyczki, albo `nothing-fit`, gdy luka jest specyficzna dla zadania.

## 📥 Instalacja

Lokalnie w Twoim projekcie (zalecane):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Lub skopiuj `skills/capability-scout/` do korzenia umiejętności Twojego projektu (`.agents/skills/`, `.claude/skills/` albo `.opencode/skills/`).

**Skill towarzyszące:** capability-scout jest samowystarczalny - krok 4 przeszukuje rejestry bezpośrednio, żaden towarzyszący nie jest wymagany. Zatrzymaj [find-github-oss](https://github.com/retvil/find-github-oss) obok, jeśli chcesz zweryfikować pojedyncze repo bez discovery; [find-skills](https://github.com/vercel-labs/skills) zostaje zastąpiony wbudowanym krokiem wyszukiwania.

## 🤝 Współpraca

- Zgłaszaj błędy / propozycje funkcji przez [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Przekazuj tłumaczenia do `docs/README.<lang>.md` i `docs/CHANGELOG.<lang>.md`
- Proponuj nowe kanały rejestrów lub bramki weryfikacji

## 👤 Autor & wsparcie

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Krypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Licencja

MIT
