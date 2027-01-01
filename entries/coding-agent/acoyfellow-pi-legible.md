---
name: "pi-legible"
genre: "coding-agent"
url: "https://github.com/acoyfellow/pi-legible"
repo: "acoyfellow/pi-legible"
license: "MIT"
language: "TypeScript"
created: "2026-11-23"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 1793
archived: false
stars: 5
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2126209433537593848"]
fetched_at: "2027-01-01T22:20:16.488695+00:00"
---

# pi-legible

## 出来ること

- Piのトランスクリプト表示を整える拡張。シェル呼び出しはトップレベルの区切りごとに1ステップずつ表示し、応答や思考トレース内の対応コードブロックをフォーマッターで整形する。codemodeスクリプトはJavaScriptとして整形し、モデルには読みやすいコードを書くルールを追加する。READMEは、表示だけが変わり実行内容はモデルが書いたものと同じだと説明している。

## 目的・背景

- 長いシェル行や詰まったコードをトランスクリプト上で読みやすくすることを目的としている。

## 依存関係

- READMEによると、Biome、Ruff、gofmt、sqlformat、yamlfmtなどのフォーマッターはwasm-fmt由来のWebAssemblyビルドで、合計約4 MB。バイナリやネットワーク通信を使わないと記載されている。

## 実行条件

- Pi拡張。README記載の導入コマンドは `pi install git:github.com/acoyfellow/pi-legible`。導入後に `/reload` を実行するか、新しいセッションを開始する。20 KBを超える入力は整形せず、ストリーミング中のメッセージは完了後に整形する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install git:github.com/acoyfellow/pi-legible` を実行する。
2. `/reload` を実行するか、新しいPiセッションを開始する。

## 変更履歴

- 2027-01-01: 初回登録
