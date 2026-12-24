---
name: "pi-percy"
genre: "coding-agent"
url: "https://github.com/ghoseb/pi-percy"
repo: "ghoseb/pi-percy"
license: "MIT"
stars: 14
language: "TypeScript"
created: "2026-10-30"
updated: "2026-12-10"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 96
size_kb: 823
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2123310342616862854"]
fetched_at: "2026-12-24T22:27:20.002276+00:00"
---

# pi-percy

## 出来ること

- Piのコンテキストが満杯になる前に、古いツール出力を短い参照に置き換えたり、古いメッセージ範囲を短いノートにまとめたりできる。元のメッセージはセッションに残り、recallで検索して読み直せる。READMEによると、圧縮対象はエージェントが選び、適用前に各圧縮を検査する。

## 目的・背景

- 会話やツール出力が増える長時間のセッションで、最近のメッセージを保持しつつ古いコンテキストを小さくするためのPi拡張。READMEは、Pi標準のcompactionもフォールバックとして有効なままと説明している。

## 依存関係

- README記載の要件はPi 1.4以降とNode.js 22.6以降。古いPiバージョンはサポート対象外。

## 実行条件

- npm経由では `pi install npm:pi-percy` で導入できる。プロジェクト設定に追加する場合は `--local` を指定する。1セッションだけで使う場合は `pi -e npm:pi-percy` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pi 1.4以降とNode.js 22.6以降を用意する。
2. `pi install npm:pi-percy` を実行する。
3. Piのセッションで拡張を使う。エージェントは `compact_in_place` でindex表示やtrim・collapseを行い、`recall` で元メッセージを検索・再読できる。

## 変更履歴

- 2026-12-24: 初回登録
