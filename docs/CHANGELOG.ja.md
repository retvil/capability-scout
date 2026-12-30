# 📜 変更履歴

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**[🇬🇧 English](../CHANGELOG.md)** | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🔧 [0.1.1] - 2026-12-30

### 🐛 修正

- 📝 **pl/tr の全面再翻訳** - README と CHANGELOG の本文が、見出しだけ翻訳された英語のままだった; 完全なポーランド語とトルコ語に。
- 🇯🇵 **ja FAQ フィックス** - README.ja.md の U+FFFD 置換文字 2 個を削除。
- 🔗 **リンク修正** - find-skills / find-github-oss を全 12 言語の FAQ でリンク化; docs/ のスイッチャーと相対リンクを解決。

### ✨ 追加

- 🤝 **併用スキールの注記** - 全 README の Install セクション: find-skills は組み込みの検索ステップで置き換えられる; find-github-oss は単一リポジトリ vet のために併置。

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
