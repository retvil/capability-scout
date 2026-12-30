# 📜 Registro de cambios

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🎉 [0.1.0] - 2026-12-30

### ✨ Añadido

- 🧭 **Primer release** — descubrimiento orientado por capacidades de skills de agentes, servidores MCP y plugins para una tarea.
- 🔍 **Flujo de 7 pasos** — Extract, Inventory, Match, Search, Vet, Decide, Record, con un resumen al inicio.
- 🧩 **Router de tres clases** — skill (conocimiento), MCP (acceso a datos), plugin (comportamiento del harness), cada hueco enrutado al canal de registro correcto.
- 📦 **Deduplicación de inventario local** — raíces de skills de proyecto + usuario, herramientas MCP equipadas y plugins escaneados antes de cualquier búsqueda; las capacidades cubiertas cuestan cero consultas.
- 🛡️ **Puerta de lectura de seguridad** — revisión de principio a fin de archivos de instrucciones y scripts incluidos; códigos de motivos de rechazo (`no-license`, `license`, `stale`, `archived`, `runtime`, `security`, `footprint`).
- ⚙️ **`config.json` con modos de instalación** — `auto` / `propose` / `manual`, presupuesto de búsqueda, lista de licencias permitidas, ventana de actividad y profundidad de la lectura de seguridad; sobreescripción a nivel de proyecto con validación JSON al editar.
- 📝 **Archivo de bloqueo de procedencia** — `.agents/skills.lock.json` con origen, referencia, licencia, fecha, propósito y procedencia por instalación.
- 📈 **Racha de aprendizaje** — 5 propuestas aceptadas consecutivas en modo `propose` disparan una recomendación de una línea para pasar a `auto`.
- 🌍 **12 idiomas** — README y CHANGELOG traducidos: ru, uk, kk, de, fr, es, ja, pl, tr, zh, zh-TW.
