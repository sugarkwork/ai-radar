---
name: "agnix"
genre: "coding-agent"
url: "https://github.com/agent-sh/agnix"
repo: "agent-sh/agnix"
stars: 524
forks: 37
open_issues: 4
size_kb: 77130
language: "Rust"
created: "2026-01-30"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134612355090715088"]
fetched_at: "2026-12-21T00:14:15.572279+00:00"
---

# agnix

## 出来ること

- Claude Code、Codex CLI、Cursorなどの設定ファイルを静的に検査する。READMEではCLAUDE.md、SKILL.md、フック、MCP設定などを対象としている。診断、修正のプレビュー、安全な修正の適用に対応すると説明されている。

## 目的・背景

- エージェントごとに異なる設定形式や不正な記述を検出し、設定が無視される問題を調べるためのツール。検出精度や実運用上の効果は独立検証していない。

## 依存関係

- READMEにnpm、Homebrew、pip、Cargoによる導入方法が記載されている。

## 実行条件

- npmは全プラットフォーム向けの推奨方法として掲載され、HomebrewはmacOS/Linux向け。0.63.0以降のnpmパッケージ名は @avifen/agnix。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install -g @avifen/agnix で導入し、対象ディレクトリで agnix . を実行する。修正内容は agnix --dry-run --show-fixes . で確認し、安全な修正を適用する場合は agnix --fix-safe . を使う。

## 変更履歴

- 2026-12-21: 初回登録
