---
name: "OrchestKit"
genre: "coding-agent"
url: "https://github.com/yonatangross/orchestkit"
repo: "yonatangross/orchestkit"
license: "MIT"
stars: 327
language: "Shell"
created: "2025-12-31"
updated: "2026-12-27"
forks: 44
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 449679
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xuliang198241/status/2137247138266399129"]
fetched_at: "2026-12-28T01:16:20.051264+00:00"
---

# OrchestKit

## 出来ること

- READMEによると、Claude Code、Cursor、Codex、Devin、OpenCode、Muse Code、Pi、Antigravity向けのスキルやエージェントを提供し、Claude Codeではフックも利用できる。記載の対応数はホストごとに異なる。Claude Codeは35スキル・30エージェント・10フック、Cursorは35スキル・30エージェント、Codexは9スキル・4ロール。

## 目的・背景

- 開発スタックや作業上の好みをセッションごとに繰り返し説明する手間を減らし、既定の開発ワークフローや専門エージェントを利用する目的として説明されている。効果はREADMEでの作者説明。

## 依存関係

- READMEはホストごとの導入方法を案内している。Claude Codeは2.1.350以上が必要と記載。その他の依存関係の全容は、提示されたREADME範囲からは確認できない。

## 実行条件

- Claude Codeでは `claude plugin install ork --marketplace yonatangross/orchestkit` で導入する手順がREADMEに記載されている。CursorはCustomizeのプラグイン画面からGitHubリポジトリを追加する手順、skills.sh経由では `npx skills add yonatangross/orchestkit` を使う手順が記載されている。ホスト別の互換表はREADME記載であり、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeを使う場合は `claude plugin install ork --marketplace yonatangross/orchestkit` を実行する。READMEでは導入後に `/ork:setup` を実行し、リポジトリをスキャンしてスキルを提案し、MCP設定を書き込むとしている。

## 変更履歴

- 2026-12-28: 初回登録
