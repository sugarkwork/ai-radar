---
name: "pi-review"
genre: "coding-agent"
url: "https://github.com/earendil-works/pi-review"
repo: "earendil-works/pi-review"
license: "MIT"
stars: 597
language: "TypeScript"
created: "2026-04-14"
updated: "2026-07-19"
forks: 47
open_issues: 16
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 74
archived: false
flags: ["unverified"]
risk_notes: "READMEに対応OS、必要なPiのバージョン、通常のレビューで必要な依存関係の詳細は記載されていません。GitHub PRをレビューする場合は、READMEによるとghでPRをローカルにチェックアウトします。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137806041278492698"]
fetched_at: "2027-01-01T08:29:29.865632+00:00"
---

# pi-review

## 出来ること

- Piに`/review`と`/end-review`を追加し、未コミット変更、ベースブランチとの差分、指定コミット、GitHub PR、ファイルやフォルダーのスナップショットをレビューできます。READMEによると、レビュー結果には優先度付きの指摘、判定、実行可能な次の対応が含まれ、エージェント向けフィードバックと人向けの注意事項を分けます。

## 目的・背景

- Earendilが利用しているPi向けのコードレビュー手順を提供します。共有のレビュー指示を`REVIEW_GUIDELINES.md`から読み込む機能もあります。

## 依存関係

- GitHub PRのレビューでは、READMEに`gh`を使ってPRをローカルにチェックアウトするとあります。その他の依存関係はREADMEに記載されていません。

## 実行条件

- READMEはPiへのインストールコマンドとして`pi install git:github.com/earendil-works/pi-review`を案内しています。対応OSと必要なPiのバージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install git:github.com/earendil-works/pi-review`でインストールします。
2. `/review`または`/review uncommitted`を実行します。対象を指定する場合は、例として`/review branch main`、`/review commit abc123`、`/review pr 123`、`/review folder src docs`が使えます。
3. レビューセッションを終えるには`/end-review`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
