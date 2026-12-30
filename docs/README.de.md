# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Agent-Skill, das für eine Aufgabe die passenden Skills, MCP-Server und Plugins findet, prüft und installiert – mit lokaler Inventar-Entdopplung, einer Sicherheitsanalyse jedes Kandidaten und der Protokollierung der Herkunft.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Was es tut

- 🔍 **Fähigkeits-Extraktion:** zerlegt eine Aufgabe in 3–6 Fähigkeitsaussagen („muss <Verb> <Objekt> können“), nicht in Stichworte – damit die Suche dem entspricht, was der Agent *tun* muss, nicht dem, was er *sagen* muss.
- 📦 **Lokales Inventar & Entdopplung:** scannt zuerst die Skill-Roots von Projekt und Benutzer, die ausgerüsteten MCP-Tools und die Plugins. Eine Fähigkeit, die lokal bereits abgedeckt ist, kostet niemals eine Suche.
- 🧩 **Drei Werkzeugklassen, ein Router:** Skills (Wissen/Prozedur), MCP-Server (Daten/Systemzugriff), Plugins (Harness-Verhalten) – jede Lücke wird zum richtigen Kanal geroutet.
- 🛡️ **Sicherheitsanalyse:** die Instruktionsdateien jedes Kandidaten werden komplett gelesen und die mitgelieferten Skripte geprüft – ein Skill ist eine ausführbare Prompt-Instruktionsdatei, also Angriffsfläche.
- ⚙️ **Konfigurierbare Installationsmodi:** `auto` / `propose` / `manual` über `config.json`, mit pro-Project-Override. In natürlicher Sprache ändern; der Agent editiert und JSON-validiert.
- 📝 **Herkunfts-Lock-Datei:** jede Installation wird mit Quelle, Referenz (Commit-Sha/Tag), Lizenz, Datum und der abgedeckten Fähigkeit protokolliert – maschinenlesbar, diff-freundlich, wiederverwendbar für die nächste Ausführung.
- 📈 **Lernen:** im Modus `propose` lösen fünf in Folge akzeptierte Vorschläge eine Einzeilen-Empfehlung aus, auf `auto` umzustellen.

## 🚀 Verwendung

Skill installieren und dann den Agenten fragen:

```
„Finde Skills/Tools/Plugins für den Aufbau einer RAG-Pipeline“
„Welche Fähigkeiten brauche ich für diese Aufgabe? <Aufgabenbeschreibung>“
„Habe ich bereits einen Skill für Telegram-Bots?“
„Prüfe die Tooling-Abdeckung für dieses Projekt“
```

Der Agent wird:
1. Fähigkeiten aus der Aufgabe extrahieren.
2. Lokale Skills, MCP-Tools und Plugins inventarisieren.
3. Abgleichen – abgedeckte Fähigkeiten sind erledigt, null Suchen.
4. Nur die Lücken in den Registern suchen (budgetiert).
5. Prüfen: Lizenz, Aktivität, Laufzeitumgebung, Sicherheitsanalyse.
6. Gemäß `install_mode` entscheiden (HARD STOP im Modus `propose`).
7. Alles in der Lock-Datei + im Bericht protokollieren.

## 🗺️ Workflow

| Schritt | Name | Was passiert |
|---|---|---|
| 0 | Config | `config.json` laden, Project-Override mergen |
| 1 | Extract | Aufgabe -> 3–6 Fähigkeitsaussagen |
| 2 | Inventory | Projekt-/Benutzer-Skill-Roots + MCP-Tools + Plugins |
| 3 | Match | Fähigkeit -> installiertes Tool (günstigster Pfad gewinnt) |
| 4 | Search | nur Lücken; skills.sh, GitHub, MCP-Register, Marktplätze |
| 5 | Vet | Lizenz / Aktivität / Laufzeitumgebung / Sicherheitsanalyse |
| 6 | Decide | verwenden \| installieren (Modus) \| selbst schreiben \| passt-keines |
| 7 | Record | Lock-Datei ergänzen + Lückenbericht |

## ⚙️ Konfiguration

`skills/capability-scout/config.json` wird mit dem Skill ausgeliefert:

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

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `install_mode` | `propose` | `auto` = installieren nach bestandener Prüfung; `propose` = Bericht erstellen und dann warten; `manual` = nur Bericht |
| `max_searches_per_capability` | `2` | Suchbudget pro Lücke |
| `license_allowlist` | MIT/Apache/BSD | SPDX-IDs, die Gate 1 bestehen |
| `activity_months` | `12` | maximales Alter des letzten Commits |
| `security_read` | `full` | `full` = zeilenweise Skriptprüfung; `quick` = SKILL.md + Liste |
| `lock_file` | `.agents/skills.lock.json` | Pfad der Herkunftsprotokolle |

**Wert ändern:** einfach sagen („Scout auf auto stellen“) – der Agent editiert das JSON, validiert es mit einem Parser und bestätigt. **Pro-Project-Override:** `<project>/.agents/scout.config.json` (teilweise Schlüssel OK; Projekt > Skill > eingebaute Standards).

## 🛡️ Prüfkriterien

Der Agent **lehnt** ab, wenn:

- 🚫 Nirgendwo eine LICENSE-Datei vorhanden ist
- 🚫 Die Lizenz nicht auf der Allowlist steht (einschließlich GPL/AGPL/eigenem Text)
- 🚫 Das Repository archiviert ist
- 🚫 Laufzeitumgebung passt nicht (falscher Stack, implizite globale Installationen)
- 🚫 Sicherheits-Rotflaggen: `curl | sh`, eingebackene Secrets, Exfiltrations-URLs, Sicherheitsregel-Overrides, Skripte, die außerhalb des Skill-Verzeichnisses löschen
- 🚫 Veraltet + mitgelieferte Skripte

Der Agent **inspektiert**:

- ✅ SKILL.md / Manifest komplett (die Sicherheitsanalyse)
- ✅ Jedes mitgelieferte Skript, Datei für Datei
- ✅ Die LICENSE-Datei (nicht README-Badges)
- ✅ Letzter Commit + Release-Takt
- ✅ MCP-spezifisch: Transport (lokal vs. remote), Secret-Oberfläche, Tool-Anzahl-Bloat

Vollständige Checkliste: `skills/capability-scout/references/vetting.md`.

## 📤 Ausgabeformat

Lückenbericht (immer):

| # | Fähigkeit | Klasse | Urteil | Quelle | Lizenz | Anmerkungen |
|---|---|---|---|---|---|---|
| 1 | braucht JWT-Auth-Muster | skill | abgedeckt | local: python-pro | - | im Inventar gefunden |
| 2 | braucht Redis-Anleitungen | skill | installieren | github.com/owner/repo | MIT | Prüfung bestanden; propose -> genehmigt |
| 3 | braucht DB-Zugriffstool | mcp | selbst schreiben | - | - | kein geprüfter Server passt |

Zusätzlich ein Installations-Eintrag in der Lock-Datei: Name, Klasse, Quelle, Referenz (Commit-Sha/Tag), Lizenz, Datum, Zweck.

## ❓ FAQ

**F: Worin unterscheidet sich das von [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)?**
A: Die finden *Kandidaten*. Capability Scout fügt die Schichten darum hinzu: Fähigkeits-Extraktion, lokales Inventar mit Entdopplung, MCP-/Plugin-Router, Sicherheitsanalyse, Installationsmodi und Herkunft. Die Suche wird an dieselben Register delegiert.

**F: Kann ich den Approvalschritt abschalten?**
A: Ja – `install_mode: "auto"` in `config.json`. Die Prüfung läuft weiter; nur das Approval-Gate ändert sich. `manual` deaktiviert Installieren ganz.

**F: Funktioniert der Skill offline?**
A: Nein. Inventar und Abgleich laufen offline; die Suche braucht GitHub, skills.sh und MCP-Register.

**F: Kann ich die Register und Kataloge anpassen?**
A: Ja. `skills/capability-scout/references/sources.md` (Kanäle) und `config.json` (Budget, Lizenzpolitik) editieren.

**F: Was ist, wenn nichts passt?**
A: Urteil `write-custom`: der Agent schlägt einen eigenen Skill-/Plugin-Scope vor, oder `nothing-fit`, wenn die Lücke aufgabenspezifisch ist.

## 📥 Installation

Lokal im Projekt (empfohlen):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Oder `skills/capability-scout/` in die Skill-Root des Projekts kopieren (`.agents/skills/`, `.claude/skills/` oder `.opencode/skills/`).

**Begleitskills:** capability-scout ist eigenständig - Schritt 4 durchsucht die Registries direkt, kein Begleitskill ist erforderlich. [find-github-oss](https://github.com/retvil/find-github-oss) daneben behalten für Einzel-Repo-Vetting ohne Discovery; [find-skills](https://github.com/vercel-labs/skills) wird durch den eingebauten Suchschritt ersetzt.

## 🤝 Mitwirkung

- Bugs / Feature-Requests über [GitHub Issues](https://github.com/retvil/capability-scout/issues) melden
- Übersetzungen zu `docs/README.<lang>.md` und `docs/CHANGELOG.<lang>.md` beitragen
- Neue Register-Kanäle oder Prüfgates vorschlagen

## 👤 Autor & Support

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Krypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Lizenz

MIT
