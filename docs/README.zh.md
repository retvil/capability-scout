# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Agent 技能：为任务查找、审查并安装合适的 skills、MCP 服务器和插件 - 带本地清单去重、每个候选项的 security 通读，以及 provenance 记录。**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ 功能

- 🔍 **能力提取：** 把任务分解为 3-6 条能力陈述（「需要 <动词> <对象>」），而不是关键词 - 让搜索匹配 agent 需要*做*什么。
- 📦 **本地清单与去重：** 先扫描项目级 + 用户级 skill 根目录、已装载的 MCP 工具和插件。本地已覆盖的能力零搜索成本。
- 🧩 **三类工具，一个路由器：** skills（知识/流程）、MCP 服务器（数据/系统访问）、插件（harness 行为）- 每个缺口路由到正确的渠道。
- 🛡️ **Security 通读：** 每个候选项的指令文件从头读到尾，捆绑脚本逐个审查 - skill 就是可执行的 prompt 指令文件，即攻击面。
- ⚙️ **可配置的安装模式：** 通过 `config.json` 设置 `auto` / `propose` / `manual`，支持项目级覆盖。用自然语言修改；agent 编辑并做 JSON 校验。
- 📝 **Provenance 锁文件：** 每次安装记录来源、ref（commit sha/tag）、许可证、日期和所覆盖的能力 - 机器可读、对 diff 友好。
- 📈 **学习机制：** `propose` 模式下连续 5 次被接受的提案会触发一行「切换到 `auto`」建议。

## 🚀 使用方法

安装技能后，问你的 agent：

```
"为构建 RAG pipeline 找 skills/工具/插件"
"这个任务需要哪些能力？<任务描述>"
"我已经有 Telegram bot 的 skill 了吗？"
"Scout 一下这个项目的工具覆盖"
```

Agent 将：
1. 从任务中提取能力。
2. 清点本地 skills、MCP 工具和插件。
3. 匹配 - 已覆盖的能力直接完成，零搜索。
4. 只对缺口搜索注册表（有预算）。
5. 审查：许可证、活跃度、运行时、security 通读。
6. 按 `install_mode` 决定（`propose` 模式下 HARD STOP）。
7. 全部记录到锁文件 + 报告。

## 🗺️ 工作流

| 步骤 | 名称 | 发生什么 |
|---|---|---|
| 0 | Config | 加载 `config.json`，合并项目覆盖 |
| 1 | Extract | 任务 -> 3-6 条能力陈述 |
| 2 | Inventory | 项目/用户 skill 根目录 + MCP 工具 + 插件 |
| 3 | Match | 能力 -> 已安装工具（最廉价路径获胜） |
| 4 | Search | 仅缺口；skills.sh、GitHub、MCP 注册表、市场 |
| 5 | Vet | 许可证 / 活跃度 / 运行时 / security 通读 |
| 6 | Decide | use \| install (mode) \| write-custom \| nothing-fit |
| 7 | Record | 锁文件追加 + 缺口报告 |

## ⚙️ 配置

`skills/capability-scout/config.json` 随技能附带：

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

| 键 | 默认值 | 含义 |
|---|---|---|
| `install_mode` | `propose` | `auto` = 审查通过后安装；`propose` = 报告后等待；`manual` = 仅报告 |
| `max_searches_per_capability` | `2` | 每个缺口的搜索预算 |
| `license_allowlist` | MIT/Apache/BSD | 通过 Gate 1 的 SPDX id |
| `activity_months` | `12` | 最近 commit 的最大年龄 |
| `security_read` | `full` | `full` = 逐行审查脚本；`quick` = SKILL.md + 清单 |
| `lock_file` | `.agents/skills.lock.json` | provenance 记录路径 |

**修改值：** 直接说（「把 scout 切到 auto」）- agent 编辑 JSON、用解析器校验并确认。**项目级覆盖：** `<project>/.agents/scout.config.json`（部分键即可；项目 > 技能 > 内置默认）。

## 🛡️ 审查标准

Agent **拒绝**以下候选项：

- 🚫 任何地方都没有 LICENSE 文件
- 🚫 许可证不在 allowlist 内（含 GPL/AGPL/自定义）
- 🚫 已归档的仓库
- 🚫 运行时不匹配（错误的栈、隐含的全局安装）
- 🚫 Security 红旗：`curl | sh`、内嵌密钥、exfiltration URL、覆盖安全规则、删除 skill 目录之外文件的脚本
- 🚫 过期 + 捆绑脚本

Agent **检查**：

- ✅ SKILL.md / 清单从头到尾（security 通读）
- ✅ 每个捆绑脚本，逐文件
- ✅ LICENSE 文件（不是 README 徽章）
- ✅ 最近 commit + 发布节奏
- ✅ MCP 专属：传输方式（本地 vs 远程）、密钥暴露面、工具数量膨胀

完整清单：`skills/capability-scout/references/vetting.md`。

## 📤 输出格式

缺口报告（始终输出）：

| # | 能力 | 类别 | 判定 | 来源 | 许可证 | 备注 |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | 清单中匹配 |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | 审查通过；propose -> 批准 |
| 3 | need DB access tool | mcp | write-custom | - | - | 没有合适的服务器 |

外加追加到锁文件的安装记录：name、class、source、ref（commit sha/tag）、license、日期、purpose。

## ❓ FAQ

**Q：和 [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss) 有什么区别？**
A：那两个找*候选项*。Capability Scout 加上它们周围的层：能力提取、本地清单去重、MCP/插件路由、security 通读、安装模式和 provenance。搜索委托给相同的注册表。

**Q：可以关掉审批步骤吗？**
A：可以 - `config.json` 中设 `install_mode: "auto"`。审查照跑；只变审批门。`manual` 完全禁用安装。

**Q：技能能离线工作吗？**
A：不能。清单和匹配是离线的；搜索需要 GitHub、skills.sh 和 MCP 注册表。

**Q：可以自定义注册表和目录吗？**
A：可以。编辑 `skills/capability-scout/references/sources.md`（渠道）和 `config.json`（预算、许可证策略）。

**Q：什么都不合适怎么办？**
A：判定 `write-custom`：agent 提议自定义 skill/插件的范围，或缺口是任务特有则 `nothing-fit`。

## 📥 安装

项目本地（推荐）：

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

或把 `skills/capability-scout/` 复制到项目的 skill 根目录（`.agents/skills/`、`.claude/skills/` 或 `.opencode/skills/`）。

**配套 skill:** capability-scout 是自包含的 - 步骤 4 直接搜索各 registry，无需任何配套。如果想在 discovery 之外单独 vet 一个仓库，可并装 [find-github-oss](https://github.com/retvil/find-github-oss)；[find-skills](https://github.com/vercel-labs/skills) 已被内置搜索步骤取代。

## 🤝 贡献

- Bug / 功能请求：[GitHub Issues](https://github.com/retvil/capability-scout/issues)
- 翻译贡献：`docs/README.<lang>.md` 和 `docs/CHANGELOG.<lang>.md`
- 新的注册表渠道或审查门建议

## 👤 作者与支持

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Crypto：**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 许可证

MIT