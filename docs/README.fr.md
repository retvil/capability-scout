# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Skill agentique qui trouve, évalue et installe les bons skills, serveurs MCP et plugins pour une tâche – avec dédoublonnage de l'inventaire local, lecture de sécurité de chaque candidat et enregistrement de la provenance.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Ce qu'il fait

- 🔍 **Extraction de capacités :** décompose une tâche en 3 à 6 énoncés de capacité (« doit pouvoir <verbe> <objet> »), pas en mots-clés – la recherche correspond donc à ce que l'agent doit *faire*, pas à ce qu'il doit *dire*.
- 📦 **Inventaire local & dédoublonnage :** scanne d'abord les racines de skills projet + utilisateur, les outils MCP équipés et les plugins. Une capacité déjà couverte localement ne coûte jamais une recherche.
- 🧩 **Trois classes d'outils, un routeur :** skills (connaissance/procédure), serveurs MCP (accès données/système), plugins (comportement du harness) – chaque lacune est routée vers le bon canal.
- 🛡️ **Lecture de sécurité :** les fichiers d'instruction de chaque candidat sont lus de bout en bout et les scripts inclus examinés – un skill est un fichier de prompt-instruction exécutable, donc une surface d'attaque.
- ⚙️ **Modes d'installation configurables :** `auto` / `propose` / `manual` via `config.json`, avec surcharge par projet. Changez en langage naturel ; l'agent modifie et valide le JSON.
- 📝 **Fichier de verrouillage de provenance :** chaque installation est consignée avec source, référence (sha de commit/tag), licence, date et capacité couverte – lisible par machine, amical aux diffs, réutilisable par la prochaine exécution.
- 📈 **Apprentissage :** en mode `propose`, cinq propositions acceptées d'affilée déclenchent une recommandation en une ligne pour passer à `auto`.

## 🚀 Utilisation

Installez le skill, puis demandez à votre agent :

```
« Trouve des skills/ou-plugins pour construire un pipeline RAG »
« Quelles capacités me sont nécessaires pour cette tâche ? <description de la tâche> »
« Ai-je déjà un skill pour les bots Telegram ? »
« Sonde la couverture outillage de ce projet »
```

L'agent va :
1. Extraire les capacités de la tâche.
2. Inventorier les skills locaux, outils MCP et plugins.
3. Croiser – les capacités couvertes sont faites, zéro recherche.
4. Chercher uniquement les lacunes dans les registres (budgété).
5. Évaluer : licence, activité, runtime, lecture de sécurité.
6. Décider selon `install_mode` (STOP DUR en `propose`).
7. Tout consigner dans le fichier de verrouillage + rapport.

## 🗺️ Workflow

| Étape | Nom | Ce qui se passe |
|---|---|---|
| 0 | Config | charger `config.json`, fusionner la surcharge projet |
| 1 | Extract | tâche -> 3 à 6 énoncés de capacité |
| 2 | Inventory | racines de skills projet/utilisateur + outils MCP + plugins |
| 3 | Match | capacité -> outil installé (chemin le moins coûteux gagne) |
| 4 | Search | lacunes seulement ; skills.sh, GitHub, registres MCP, marketplaces |
| 5 | Vet | licence / activité / runtime / lecture de sécurité |
| 6 | Decide | utiliser \| installer (mode) \| écrire-le-soi-même \| rien-qui-convienne |
| 7 | Record | ajout au fichier de verrouillage + rapport des lacunes |

## ⚙️ Configuration

`skills/capability-scout/config.json` est livré avec le skill :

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

| Clé | Défaut | Signification |
|---|---|---|
| `install_mode` | `propose` | `auto` = installer après évaluation positive ; `propose` = rapport puis attente ; `manual` = rapport seul |
| `max_searches_per_capability` | `2` | budget de recherche par lacune |
| `license_allowlist` | MIT/Apache/BSD | identifiants SPDX qui passent la porte 1 |
| `activity_months` | `12` | âge maximal du dernier commit |
| `security_read` | `full` | `full` = revue de script ligne par ligne ; `quick` = SKILL.md + liste |
| `lock_file` | `.agents/skills.lock.json` | chemin du registre de provenance |

**Changer une valeur :** dites-le (« passe scout en auto ») – l'agent modifie le JSON, le valide avec un parseur et confirme. **Surcharge par projet :** `<project>/.agents/scout.config.json` (clés partielles OK ; projet > skill > valeurs intégrées).

## 🛡️ Critères d'évaluation

L'agent **rejette** les candidats qui ont :

- 🚫 Pas de fichier LICENSE nulle part
- 🚫 Licence hors liste autorisée (GPL/AGPL/licence maison incluses)
- 🚫 Dépôt archivé
- 🚫 Inadéquation de runtime (mauvaise stack, installations globales implicites)
- 🚫 Signaux de sécurité rouges : `curl | sh`, secrets intégrés, URL d'exfiltration, contournements de règles de sécurité, scripts qui suppriment hors du répertoire du skill
- 🚫 Obsolète + scripts inclus

L'agent **inspecte** :

- ✅ SKILL.md / manifeste de bout en bout (la lecture de sécurité)
- ✅ Chaque script inclus, fichier par fichier
- ✅ Le fichier LICENSE (pas les badges du README)
- ✅ Dernier commit + cadence de release
- ✅ Spécifique MCP : transport (local vs distant), surface des secrets, gonflement du nombre d'outils

Checklist complète : `skills/capability-scout/references/vetting.md`.

## 📤 Format de sortie

Rapport des lacunes (toujours) :

| # | Capacité | Classe | Verdict | Source | Licence | Notes |
|---|---|---|---|---|---|---|
| 1 | a besoin de modèles d'auth JWT | skill | couverte | local: python-pro | - | trouvée dans l'inventaire |
| 2 | a besoin de conseils Redis | skill | installer | github.com/owner/repo | MIT | évaluation positive ; propose -> approuvé |
| 3 | a besoin d'un outil d'accès BDD | mcp | écrire-le-soi-même | - | - | aucun serveur évalué ne convient |

Plus un enregistrement d'installation ajouté au fichier de verrouillage : nom, classe, source, référence (sha de commit/tag), licence, date, finalité.

## ❓ FAQ

**Q : En quoi cela diffère-t-il de [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss) ?**
R : Ceux-là trouvent des *candidats*. Capability Scout ajoute les couches autour : extraction de capacités, inventaire local avec dédoublonnage, routage MCP/plugins, lecture de sécurité, modes d'installation et provenance. La recherche est déléguée aux mêmes registres.

**Q : Puis-je désactiver l'étape d'approbation ?**
R : Oui – `install_mode: "auto"` dans `config.json`. L'évaluation s'exécute toujours ; seule la porte d'approbation change. `manual` désactive complètement l'installation.

**Q : Le skill fonctionne-t-il hors ligne ?**
R : Non. L'inventaire et le croisement sont hors ligne ; la recherche exige GitHub, skills.sh et les registres MCP.

**Q : Puis-je personnaliser les registres et catalogues ?**
R : Oui. Modifiez `skills/capability-scout/references/sources.md` (canaux) et `config.json` (budget, politique de licence).

**Q : Que faire si rien ne convient ?**
R : Verdict `write-custom` : l'agent propose un périmètre de skill/plugin sur mesure, ou `nothing-fit` si la lacune est propre à la tâche.

## 📥 Installation

Local à votre projet (recommandé) :

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Ou copiez `skills/capability-scout/` dans la racine de skills de votre projet (`.agents/skills/`, `.claude/skills/` ou `.opencode/skills/`).

**Skills compagnons :** capability-scout est autonome - l'étape 4 interroge les registres directement, aucun compagnon n'est requis. Gardez [find-github-oss](https://github.com/retvil/find-github-oss) à côté pour le vet d'un seul dépôt sans discovery ; [find-skills](https://github.com/vercel-labs/skills) est remplacé par l'étape de recherche intégrée.

## 🤝 Contribution

- Signalez bugs / demandes de fonctionnalités via [GitHub Issues](https://github.com/retvil/capability-scout/issues)
- Contribuez des traductions à `docs/README.<lang>.md` et `docs/CHANGELOG.<lang>.md`
- Proposez de nouveaux canaux de registres ou portes d'évaluation

## 👤 Auteur & support

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Crypto :**

- ₿ BTC : `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON : `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20) : `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20) : `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL) : `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Licence

MIT
