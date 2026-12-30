# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Skill para agentes que encuentra, evalúa e instala los skills, servidores MCP y plugins adecuados para una tarea, con deduplicación de inventario local, lectura de seguridad de cada candidato y registro de procedencia.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Qué hace

- 🔍 **Extracción de capacidades:** decompone una tarea en 3-6 enunciados de capacidad ("necesito <verbo> <objeto>"), no palabras clave, de modo que la búsqueda coincida con lo que el agente debe *hacer*, no con lo que debe *decir*.
- 📦 **Inventario local y deduplicación:** primero escanea las raíces de skills del proyecto y del usuario, las herramientas MCP equipadas y los plugins. Una capacidad ya cubierta localmente nunca cuesta una búsqueda.
- 🧩 **Tres clases de herramientas, un router:** skills (conocimiento/procedimiento), servidores MCP (acceso a datos/sistema), plugins (comportamiento del harness): cada hueco se enruta por el canal correcto.
- 🛡️ **Lectura de seguridad:** los archivos de instrucciones de cada candidato se leen de principio a fin y los scripts incluidos se revisan, porque un skill es un archivo de instrucciones ejecutable, es decir, superficie de ataque.
- ⚙️ **Modos de instalación configurables:** `auto` / `propose` / `manual` mediante `config.json`, con sobreescripción por proyecto. Se cambia en lenguaje natural; el agente edita y valida el JSON.
- 📝 **Archivo de bloqueo de procedencia:** cada instalación queda registrada con origen, referencia (sha de commit/tag), licencia, fecha y la capacidad que cubre: legible por máquina, apto para diffs, reutilizable en la siguiente ejecución.
- 📈 **Aprendizaje:** en modo `propose`, cinco propuestas aceptadas consecutivas disparan una recomendación de una línea para pasar a `auto`.

## 🚀 Cómo usarlo

Instala el skill y luego pídele a tu agente:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

El agente hará lo siguiente:
1. Extraer capacidades de la tarea.
2. Inventario de skills locales, herramientas MCP y plugins.
3. Coincidencias: las capacidades cubiertas están hechas, cero búsquedas.
4. Buscar en registros solo para los huecos (con presupuesto).
5. Evaluar: licencia, actividad, runtime, lectura de seguridad.
6. Decidir según `install_mode` (DETENIDO FIRME en `propose`).
7. Registrarlo todo en el archivo de bloqueo + informe.

## 🗺️ Flujo de trabajo

| Paso | Nombre | Qué sucede |
|---|---|---|
| 0 | Config | cargar `config.json`, fusionar sobreescripción del proyecto |
| 1 | Extract | tarea -> 3-6 enunciados de capacidad |
| 2 | Inventory | raíces de skills de proyecto/usuario + herramientas MCP + plugins |
| 3 | Match | capacidad -> herramienta instalada (gana el camino más barato) |
| 4 | Search | solo huecos; skills.sh, GitHub, registros MCP, marketplaces |
| 5 | Vet | licencia / actividad / runtime / lectura de seguridad |
| 6 | Decide | usar \| instalar (modo) \| escribir-a-medida \| nada-ajusta |
| 7 | Record | añadir al archivo de bloqueo + informe de huecos |

## ⚙️ Configuración

`skills/capability-scout/config.json` se distribuye con el skill:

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

| Clave | Valor por defecto | Significado |
|---|---|---|
| `install_mode` | `propose` | `auto` = instalar tras evaluación en verde; `propose` = informar y esperar; `manual` = solo informar |
| `max_searches_per_capability` | `2` | presupuesto de búsqueda por hueco |
| `license_allowlist` | MIT/Apache/BSD | ids SPDX que pasan la Puerta 1 |
| `activity_months` | `12` | antigüedad máxima del último commit |
| `security_read` | `full` | `full` = revisión de scripts a nivel de línea; `quick` = SKILL.md + listado |
| `lock_file` | `.agents/skills.lock.json` | ruta del registro de procedencia |

**Cambiar un valor:** dilo ("cambia scout a auto") — el agente edita el JSON, lo valida con un parser y lo confirma. **Sobreescripción por proyecto:** `<project>/.agents/scout.config.json` (se admiten claves parciales; proyecto > skill > valores por defecto integrados).

## 🛡️ Criterios de evaluación

El agente **rechaza** candidatos con:

- 🚫 Sin archivo LICENSE en ninguna parte
- 🚫 Licencia fuera de la lista permitida (incluidas GPL/AGPL/personalizada)
- 🚫 Repositorio archivado
- 🚫 Descuadre de runtime (stack equivocado, instalaciones globales implícitas)
- 🚫 Señales de seguridad: `curl | sh`, secretos incrustados, URLs de exfiltración, anulaciones de reglas de seguridad, scripts que eliminan fuera del directorio del skill
- 🚫 Obsoleto + scripts incluidos

El agente **inspecciona**:

- ✅ SKILL.md / manifiesto de principio a fin (la lectura de seguridad)
- ✅ Cada script incluido, archivo por archivo
- ✅ Archivo LICENSE (no las insignias del README)
- ✅ Último commit + periodicidad de releases
- ✅ Específico de MCP: transporte (local vs remoto), superficie de secretos, hinchazón del número de herramientas

Checklist completo: `skills/capability-scout/references/vetting.md`.

## 📤 Formato de salida

Informe de huecos (siempre):

| # | Capacidad | Clase | Veredicto | Origen | Licencia | Notas |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | matched in inventory |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | vet green; propose -> approved |
| 3 | need DB access tool | mcp | write-custom | - | - | no vetted server fits |

Además, un registro de instalación añadido al archivo de bloqueo: nombre, clase, origen, referencia (sha de commit/tag), licencia, fecha y propósito.

## ❓ FAQ

**P: ¿En qué se diferencia esto de [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)?**
R: Esos encuentran *candidatos*. Capability Scout añade las capas alrededor: extracción de capacidades, deduplicación de inventario local, enrutamiento MCP/plugin, lectura de seguridad, modos de instalación y procedencia. Delega la búsqueda en los mismos registros.

**P: ¿Puedo desactivar el paso de aprobación?**
R: Sí — `install_mode: "auto"` en `config.json`. La evaluación sigue ejecutándose; solo cambia la puerta de aprobación. `manual` desactiva por completo la instalación.

**P: ¿El skill funciona sin conexión?**
R: No. El inventario y las coincidencias son sin conexión; la búsqueda necesita GitHub, skills.sh y los registros MCP.

**P: ¿Puedo personalizar los registros y catálogos?**
R: Sí. Edita `skills/capability-scout/references/sources.md` (canales) y `config.json` (presupuesto, política de licencias).

**P: ¿Qué pasa si nada encaja?**
R: Veredicto `write-custom`: el agente propone un alcance de skill/plugin a medida, o `nothing-fit` cuando el hueco es específico de la tarea.

## 📥 Instalación

Local en tu proyecto (recomendado):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

O copia `skills/capability-scout/` en la raíz de skills de tu proyecto (`.agents/skills/`, `.claude/skills/` o `.opencode/skills/`).

**Skills complementarios:** capability-scout es autónomo - el paso 4 busca en los registros directamente, no se requiere ninguno. Mantén [find-github-oss](https://github.com/retvil/find-github-oss) a mano para el vet de un solo repo sin discovery; [find-skills](https://github.com/vercel-labs/skills) queda sustituido por el paso de búsqueda integrado.

## 🤝 Colaboración

- Informa de errores / peticiones de características vía [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Contribuye con traducciones a `docs/README.<lang>.md` y `docs/CHANGELOG.<lang>.md`
- Suger nuevos canales de registro o puertas de evaluación

## 👤 Autor y soporte

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Cripto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Licencia

MIT
