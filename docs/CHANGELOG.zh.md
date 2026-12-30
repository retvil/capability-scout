# 📜 更新日志

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🎉 [0.1.0] - 2026-12-30

### ✨ 新增

- 🧭 **首个发布** - 面向任务的 agent skills、MCP 服务器和插件的能力驱动发现。
- 🔍 **7 步工作流** - Extract、Inventory、Match、Search、Vet、Decide、Record，顶部带 TL;DR。
- 🧩 **三类路由器** - skill（知识）、MCP（数据访问）、插件（harness 行为），每个缺口路由到正确的注册表渠道。
- 📦 **本地清单去重** - 项目级 + 用户级 skill 根目录、已装载 MCP 工具、插件在任何搜索前扫描；已覆盖能力零查询。
- 🛡️ **Security 通读门** - 指令文件和捆绑脚本的端到端审查；拒绝原因代码（`no-license`、`license`、`stale`、`archived`、`runtime`、`security`、`footprint`）。
- ⚙️ **带安装模式的 `config.json`** - `auto` / `propose` / `manual`、搜索预算、许可证 allowlist、活跃度窗口、security 通读深度；编辑时 JSON 校验的项目级覆盖。
- 📝 **Provenance 锁文件** - `.agents/skills.lock.json`，每次安装含 source、ref、license、date、purpose 和 origin。
- 📈 **学习连击** - `propose` 模式下连续 5 次被接受的提案触发一行切换 `auto` 建议。
- 🌍 **12 种语言** - README 和 CHANGELOG 翻译：ru、uk、kk、de、fr、es、ja、pl、tr、zh、zh-TW。