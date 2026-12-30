# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Agent 技能：為任務尋找、審查並安裝合適的 skills、MCP 伺服器與外掛 - 帶本地清單去重、每個候選項的 security 通讀，以及 provenance 記錄。**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ 功能

- 🔍 **能力提取：** 把任務分解為 3-6 條能力陳述（「需要 <動詞> <對象>」），而不是關鍵字 - 讓搜尋比對 agent 需要*做*什麼。
- 📦 **本地清單與去重：** 先掃描專案級 + 使用者級 skill 根目錄、已載入的 MCP 工具和外掛。本地已覆蓋的能力零搜尋成本。
- 🧩 **三類工具，一個路由器：** skills（知識/流程）、MCP 伺服器（資料/系統存取）、外掛（harness 行為）- 每個缺口路由到正確的通路。
- 🛡️ **Security 通讀：** 每個候選項的指令檔從頭讀到尾，捆綁指令碼逐層審查 - skill 就是可執行的 prompt 指令檔，即攻擊面。
- ⚙️ **可設定的安裝模式：** 透過 `config.json` 設定 `auto` / `propose` / `manual`，支援專案級覆寫。用自然語言修改；agent 編輯並做 JSON 驗證。
- 📝 **Provenance 鎖檔：** 每次安裝記錄來源、ref（commit sha/tag）、授權、日期和所覆蓋的能力 - 機器可讀、對 diff 友善。
- 📈 **學習機制：** `propose` 模式下連續 5 次被接受的提案會觸發一行「切換到 `auto`」建議。

## 🚀 使用方式

安裝技能後，問你的 agent：

```
"為建構 RAG pipeline 找 skills/工具/外掛"
"這個任務需要哪些能力？<任務描述>"
"我已經有 Telegram bot 的 skill 了嗎？"
"Scout 一下這個專案的工具覆蓋"
```

Agent 將：
1. 從任務中提取能力。
2. 清點本地 skills、MCP 工具和外掛。
3. 比對 - 已覆蓋的能力直接完成，零搜尋。
4. 只對缺口搜尋註冊表（有預算）。
5. 審查：授權、活躍度、執行環境、security 通讀。
6. 依 `install_mode` 決定（`propose` 模式下 HARD STOP）。
7. 全部記錄到鎖檔 + 報告。

## 🗺️ 工作流程

| 步驟 | 名稱 | 發生什麼 |
|---|---|---|
| 0 | Config | 載入 `config.json`，合併專案覆寫 |
| 1 | Extract | 任務 -> 3-6 條能力陳述 |
| 2 | Inventory | 專案/使用者 skill 根目錄 + MCP 工具 + 外掛 |
| 3 | Match | 能力 -> 已安裝工具（最廉價路徑獲勝） |
| 4 | Search | 僅缺口；skills.sh、GitHub、MCP 註冊表、市集 |
| 5 | Vet | 授權 / 活躍度 / 執行環境 / security 通讀 |
| 6 | Decide | use \| install (mode) \| write-custom \| nothing-fit |
| 7 | Record | 鎖檔追加 + 缺口報告 |

## ⚙️ 設定

`skills/capability-scout/config.json` 隨技能附帶：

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

| 鍵 | 預設值 | 含義 |
|---|---|---|
| `install_mode` | `propose` | `auto` = 審查通過後安裝；`propose` = 報告後等待；`manual` = 僅報告 |
| `max_searches_per_capability` | `2` | 每個缺口的搜尋預算 |
| `license_allowlist` | MIT/Apache/BSD | 通過 Gate 1 的 SPDX id |
| `activity_months` | `12` | 最近 commit 的最大年齡 |
| `security_read` | `full` | `full` = 逐行審查指令碼；`quick` = SKILL.md + 清單 |
| `lock_file` | `.agents/skills.lock.json` | provenance 記錄路徑 |

**修改值：** 直接說（「把 scout 切到 auto」）- agent 編輯 JSON、用解析器驗證並確認。**專案級覆寫：** `<project>/.agents/scout.config.json`（部分鍵即可；專案 > 技能 > 內建預設）。

## 🛡️ 審查標準

Agent **拒絕**以下候選項：

- 🚫 任何地方都沒有 LICENSE 檔
- 🚫 授權不在 allowlist 內（含 GPL/AGPL/自訂）
- 🚫 已封存倉庫
- 🚫 執行環境不匹配（錯誤的堆疊、隐含的全域安裝）
- 🚫 Security 紅旗：`curl | sh`、內嵌金鑰、exfiltration URL、覆蓋安全規則、刪除 skill 目錄之外檔案的指令碼
- 🚫 過期 + 捆綁指令碼

Agent **檢查**：

- ✅ SKILL.md / 清單從頭到尾（security 通讀）
- ✅ 每個捆綁指令碼，逐檔案
- ✅ LICENSE 檔案（不是 README 徽章）
- ✅ 最近 commit + 發行節奏
- ✅ MCP 專屬：傳輸方式（本地 vs 遠端）、金鑰暴露面、工具數量膨脹

完整清單：`skills/capability-scout/references/vetting.md`。

## 📤 輸出格式

缺口報告（always 輸出）：

| # | 能力 | 類別 | 判定 | 來源 | 授權 | 備註 |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | 清單中比對 |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | 審查通過；propose -> 批准 |
| 3 | need DB access tool | mcp | write-custom | - | - | 沒有合適的伺服器 |

外加追加到鎖檔的安裝記錄：name、class、source、ref（commit sha/tag）、license、日期、purpose。

## ❓ FAQ

**Q：和 [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss) 有什麼區別？**
A：那兩個找*候選項*。Capability Scout 加上它們周圍的層：能力提取、本地清單去重、MCP/外掛路由、security 通讀、安裝模式和 provenance。搜尋委託給相同的註冊表。

**Q：可以關掉審批步驟嗎？**
A：可以 - `config.json` 中設 `install_mode: "auto"`。審查照跑；只變審批門。`manual` 完全停用安裝。

**Q：技能能離線運作嗎？**
A：不能。清單和比對是離線的；搜尋需要 GitHub、skills.sh 和 MCP 註冊表。

**Q：可以自訂註冊表和目錄嗎？**
A：可以。編輯 `skills/capability-scout/references/sources.md`（通路）和 `config.json`（預算、授權原則）。

**Q：都不合適怎麼辦？**
A：判定 `write-custom`：agent 提議自訂 skill/外掛的範圍，或缺口是任務特有則 `nothing-fit`。

## 📥 安裝

專案本地（推薦）：

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

或把 `skills/capability-scout/` 複製到專案的 skill 根目錄（`.agents/skills/`、`.claude/skills/` 或 `.opencode/skills/`）。

**配套 skill:** capability-scout 是自包含的 - 步驟 4 直接搜尋各 registry，無需任何配套。如果想在 discovery 之外單獨 vet 一個倉庫，可並裝 [find-github-oss](https://github.com/retvil/find-github-oss)；[find-skills](https://github.com/vercel-labs/skills) 已被內建搜尋步驟取代。

## 🤝 貢獻

- Bug / 功能請求：[GitHub Issues](https://github.com/retvil/capability-scout/issues)
- 翻譯貢獻：`docs/README.<lang>.md` 和 `docs/CHANGELOG.<lang>.md`
- 新的註冊表通路或審查門建議

## 👤 作者與支援

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Crypto：**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 授權

MIT