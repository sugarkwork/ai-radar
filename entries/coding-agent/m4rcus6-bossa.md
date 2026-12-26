---
name: "Bossa"
genre: "coding-agent"
url: "https://github.com/M4rcus6/bossa"
repo: "M4rcus6/bossa"
license: "MIT"
stars: 1
language: "Shell"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 189
archived: false
flags: ["unverified"]
risk_notes: "READMEではearly versionとされ、手法はパック公開前に行った1回の実行に基づくと記載されています。証明は証明言語での版に適用され、移植後のコードはテスト対象ですが証明の対象外です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136299081752629491"]
fetched_at: "2026-12-26T22:38:49.333073+00:00"
---

# Bossa

## 出来ること

- Claude Code用のスキルを使い、改善候補の検索、プロジェクトのセットアップ、契約の選択、ベンチマーク、証明付きの最適化、プロジェクト本来の言語への移植とテスト、ドラフトissueとpull requestの作成を順に進めます。READMEでは、証明が適用されるのは証明言語での版であり、移植版はテストすると説明しています。

## 目的・背景

- オープンソースプロジェクトのコードを契約に沿って高速化し、証明とベンチマークを添えた変更提案につなげるためのスキル集です。READMEによると、手法はパック公開前に行ったH3へのpull requestの1回の実行に基づいています。

## 依存関係

- Linux x86-64、git、gh、およびrattleとanttのスキルを含む動作するRattleが必要です。

## 実行条件

- Claude Code 2.1.275以降が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 作業用の空フォルダーでClaudeを起動し、READMEの順に`/bossa:search`、`/bossa:setup`、`/bossa:contract`、`/bossa:benchmark`、`/bossa:solve`、`/bossa:port`、`/bossa:pr`を実行します。各ステップの出力を読み、必要なら質問や修正をしてから次へ進みます。READMEには`/bossa:bossa`で一連のスキルを進める方法も記載されています。

## 変更履歴

- 2026-12-26: 初回登録
