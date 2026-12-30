# 📜 更新日誌

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 修正

- 📝 **pl/tr 完整重譯** - README 和 CHANGELOG 正文此前只有標題被翻譯、正文仍是英文; 現為完整的波蘭語和土耳其語。
- 🇯🇵 **ja FAQ 修正** - 移除 README.ja.md 中的 2 個 U+FFFD 取代字元。
- 🔗 **連結修正** - find-skills / find-github-oss 在全部 12 種語言的 FAQ 中加連結; docs/ 切換器和相對連結已解決。

### ✨ 新增

- 🤝 **配套 skill 註記** - 所有 README 的 Install 部分: find-skills 被內建搜尋步驟取代; find-github-oss 保留用於單倉庫 vet。

## 🎉 [0.1.0] - 2026-12-30

### ✨ 新增

- 🧭 **首個發布** - 面向任務的 agent skills、MCP 伺服器和外掛的能力驅動發現。
- 🔍 **7 步工作流程** - Extract、Inventory、Match、Search、Vet、Decide、Record，頂部帶 TL;DR。
- 🧩 **三類路由器** - skill（知識）、MCP（資料存取）、外掛（harness 行為），每個缺口路由到正確的註冊表通路。
- 📦 **本地清單去重** - 專案級 + 使用者級 skill 根目錄、已載入 MCP 工具、外掛在任何搜尋前掃描；已覆蓋能力零查詢。
- 🛡️ **Security 通讀門** - 指令檔和捆綁指令碼的端到端審查；拒絕原因代碼（`no-license`、`license`、`stale`、`archived`、`runtime`、`security`、`footprint`）。
- ⚙️ **帶安裝模式的 `config.json`** - `auto` / `propose` / `manual`、搜尋預算、授權 allowlist、活躍度視窗、security 通讀深度；編輯時 JSON 驗證的專案級覆寫。
- 📝 **Provenance 鎖檔** - `.agents/skills.lock.json`，每次安裝含 source、ref、license、date、purpose 和 origin。
- 📈 **學習連擊** - `propose` 模式下連續 5 次被接受的提案觸發一行切換 `auto` 建議。
- 🌍 **12 種語言** - README 和 CHANGELOG 翻譯：ru、uk、kk、de、fr、es、ja、pl、tr、zh、zh-TW。