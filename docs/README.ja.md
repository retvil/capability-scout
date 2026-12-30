# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**タスクに必要なスキル、MCP サーバー、プラグインを発見し、検証してインストールするエージェント向けスキル。ローカルインベントリの重複排除、各候補のセキュリティ読取、出所記録を備える。**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ できること

- 🔍 **能力抽出:** タスクを 3〜6 の能力記述（「<動詞> <対象> が必要」）に分解する。キーワードではなく、エージェントが *する* べきことに検索が一致する。
- 📦 **ローカルインベントリと重複排除:** まずプロジェクト・ユーザーのスキルルートを走査し、装着済み MCP ツールとプラグインを確認する。ローカルでカバー済みの能力は検索コストゼロ。
- 🧩 **3 種類のツールクラス、1 つのルーター:** スキル（知識/手順）、MCP サーバー（データ/システムアクセス）、プラグイン（ハーネスの挙動）。ギャップごとに正しいチャンネルへルーティングする。
- 🛡️ **セキュリティ読取:** 各候補の指示ファイルを読み切り、バンドルされたスクリプトをレビューする。スキルは実行可能なプロンプト指示ファイルであり、攻撃対象領域だからだ。
- ⚙️ **インストールモードの設定:** `auto` / `propose` / `manual` を `config.json` で指定し、プロジェクト単位の上書きが可能。自然言語で指示するだけで、エージェントが JSON を編集・検証する。
- 📝 **出所ロックファイル:** 各インストールをソース、参照（コミット sha/tag）、ライセンス、日付、対応する能力とともに記録。機械可読・diff に親和的・次回の実行で再利用可能。
- 📈 **学習:** `propose` モードでは、5 回の連続した承認で `auto` への切替を促す 1 行の推奨が出る。

## 🚀 使い方

スキルをインストールし、エージェントに依頼する:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

エージェントの動作:
1. タスクから能力を抽出。
2. ローカルのスキル、MCP ツール、プラグインを棚卸し。
3. 照合 — カバー済みの能力は完了、検索ゼロ。
4. ギャップのみレジストリを検索（予算付き）。
5. 検証: ライセンス、活動状況、ランタイム、セキュリティ読取。
6. `install_mode` に従い判断（`propose` は HARD STOP）。
7. ロックファイル + レポートにすべて記録。

## 🗺️ ワークフロー

| ステップ | 名称 | 内容 |
|---|---|---|
| 0 | Config | `config.json` を読み込み、プロジェクト上書きをマージ |
| 1 | Extract | タスク -> 3〜6 の能力記述 |
| 2 | Inventory | プロジェクト/ユーザーのスキルルート + MCP ツール + プラグイン |
| 3 | Match | 能力 -> 導入済みツール（最も安価な経路が優先） |
| 4 | Search | ギャップのみ; skills.sh、GitHub、MCP レジストリ、マーケットプレイス |
| 5 | Vet | ライセンス / 活動 / ランタイム / セキュリティ読取 |
| 6 | Decide | 使う \| インストール（モード） \| 自前実装 \| 該当なし |
| 7 | Record | ロックファイルへの追記 + ギャップレポート |

## ⚙️ 設定

`skills/capability-scout/config.json` がスキルに同梱:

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

| キー | 既定値 | 意味 |
|---|---|---|
| `install_mode` | `propose` | `auto` = 検証合格後にインストール; `propose` = レポートして待機; `manual` = レポートのみ |
| `max_searches_per_capability` | `2` | ギャップごとの検索予算 |
| `license_allowlist` | MIT/Apache/BSD | ゲート 1 を通る SPDX ID |
| `activity_months` | `12` | 最終コミットからの最大経過月数 |
| `security_read` | `full` | `full` = スクリプトの行単位レビュー; `quick` = SKILL.md + 一覧 |
| `lock_file` | `.agents/skills.lock.json` | 出所記録のパス |

**値の書き換え:** 指示する（「scout を auto にして」）— エージェントが JSON を編集し、パーサーで検証して確認する。 **プロジェクト単位のオーバーライド:** `<project>/.agents/scout.config.json`（部分キー可; プロジェクト > スキル > 組み込み既定値）。

## 🛡️ 検証基準

エージェントは次の候補を**拒否**する:

- 🚫 LICENSE ファイルがどこにもない
- 🚫 ライセンスが許可リスト外（GPL/AGPL/独自を含む）
- 🚫 アーカイブされたリポジトリ
- 🚫 ランタイムの不一致（スタック違い、グローバルインストールの暗黙前提）
- 🚫 セキュリティの危険信号: `curl | sh`、組み込みシークレット、データ漏洩用 URL、安全ルールの無効化、スキルディレクトリ外を削除するスクリプト
- 🚫 スタイ + バンドルスクリプトあり

エージェントが**点検**するもの:

- ✅ SKILL.md / マニフェストを一通り読み切り（セキュリティ読取）
- ✅ バンドルされたスクリプトをすべて、ファイル単位で
- ✅ LICENSE ファイル（README のバッジではない）
- ✅ 最終コミット + リリース頻度
- ✅ MCP 固有: 転送方式（ローカル vs リモート）、シークレットの対象範囲、ツール数の膨張

チェックリスト全体: `skills/capability-scout/references/vetting.md`。

## 📤 出力形式

ギャップレポート（常に）:

| # | 能力 | クラス | 判定 | ソース | ライセンス | 備考 |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | matched in inventory |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | vet green; propose -> approved |
| 3 | need DB access tool | mcp | write-custom | - | - | no vetted server fits |

加えて、ロックファイルへのインストール記録: 名称、クラス、ソース、参照（コミット sha/tag）、ライセンス、日付、目的。

## ❓ FAQ

**Q: [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss) と何が違うの？**
A: それらは*候補*を見つける。Capability Scout はその周りに層を追加する: 能力抽出、ローカルインベントリの重複排除、MCP/プラグインのルーティング、セキュリティ読取、インストールモード、出所記録。検索自体は同じレジストリに委譲する。

**Q: 承認ステップはオフにできる？**
A: 可能 — `config.json` で `install_mode: "auto"` にする。検証は実行されるまま; 変わるのは承認ゲートだけ。`manual` はインストール自体を無効にする。

**Q: このスキルはオフラインで動く？**
A: 動かない。インベントリと照合はオフラインだが、検索には GitHub、skills.sh、MCP レジストリが必要。

**Q: レジストリやカタログはカスタマイズできる？**
A: 可能。`skills/capability-scout/references/sources.md`（チャンネル）と `config.json`（予算、ライセンス方針）を編集する。

**Q: 何も適合しない場合は？**
A: 判定 `write-custom`: エージェントがカスタムスキル/プラグインのスコープを提案する。ギャップがタスク固有のときは `nothing-fit`。

## 📥 インストール

プロジェクト内にローカル設置（推奨）:

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

または `skills/capability-scout/` をプロジェクトのスキルルート（`.agents/skills/`、`.claude/skills/`、`.opencode/skills/`）へコピーする。

**併用スキル:** capability-scout は自己完結している - ステップ 4 がレジストリを直接検索するため、併用は必須ではない。discovery なしで単一リポジトリだけを検査したい場合は [find-github-oss](https://github.com/retvil/find-github-oss) を併置する。[find-skills](https://github.com/vercel-labs/skills) は組み込みの検索ステップで置き換えられる。

## 🤝 貢献

- バグ報告 / フィーチャーリクエストは [GitHub Issues](https://github.com/retvil/capability-scout/issues) で
- 翻訳は `docs/README.<lang>.md` と `docs/CHANGELOG.<lang>.md` へ貢献可能
- 新しいレジストリチャンネルや検証ゲートの提案も歓迎

## 👤 著者・サポート

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**暗号資産:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 ライセンス

MIT
