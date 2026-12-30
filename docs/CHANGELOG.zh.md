# 📜 更新日志

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 修复

- 📝 **pl/tr 完整重译** - README 和 CHANGELOG 正文此前只有标题被翻译、正文仍是英文; 现为完整的波兰语和土耳其语。
- 🇯🇵 **ja FAQ 修复** - 移除 README.ja.md 中的 2 个 U+FFFD 替换字符。
- 🔗 **链接修复** - find-skills / find-github-oss 在全部 12 种语言的 FAQ 中加链接; docs/ 切换器和相对链接已解决。

### ✨ 新增

- 🤝 **配套 skill 注记** - 所有 README 的 Install 部分: find-skills 被内置搜索步骤取代; find-github-oss 保留用于单仓库 vet。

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