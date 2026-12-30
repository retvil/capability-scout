# 📜 変更履歴

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🎉 [0.1.0] - 2026-12-30

### ✨ 追加

- 🧭 **初のリリース** — 能力主導のエージェントスキル・MCP サーバー・プラグインの発見。
- 🔍 **7 ステップのワークフロー** — Extract、Inventory、Match、Search、Vet、Decide、Record、冒頭に TL;DR 付き。
- 🧩 **3 クラスのルーター** — スキル（知識）、MCP（データアクセス）、プラグイン（ハーネス挙動）。ギャップごとに正しいレジストリ・チャンネルへルーティング。
- 📦 **ローカルインベントリの重複排除** — プロジェクト + ユーザーのスキルルート、装着済み MCP ツール、プラグインを全検索の前に走査; カバー済みの能力はクエリコストゼロ。
- 🛡️ **セキュリティ読取ゲート** — 指示ファイルとバンドルスクリプトの読み切りレビュー; 拒否理由コード（`no-license`、`license`、`stale`、`archived`、`runtime`、`security`、`footprint`）。
- ⚙️ **インストールモード付き `config.json`** — `auto` / `propose` / `manual`、検索予算、ライセンス許可リスト、活動期間、セキュリティ読取の深さ; プロジェクトレベルのオーバーライドと編集時の JSON 検証。
- 📝 **出所ロックファイル** — `.agents/skills.lock.json` にインストールごとにソース、参照、ライセンス、日付、目的、出所を記録。
- 📈 **学習ストリーク** — `propose` モードで 5 回の連続承認で、`auto` へ切替を促す 1 行の推奨が出る。
- 🌍 **12 言語** — README と CHANGELOG の翻訳: ru、uk、kk、de、fr、es、ja、pl、tr、zh、zh-TW。
