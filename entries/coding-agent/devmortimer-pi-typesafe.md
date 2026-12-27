---
name: "pi-typesafe"
genre: "coding-agent"
url: "https://github.com/DevMortimer/pi-typesafe"
repo: "DevMortimer/pi-typesafe"
license: "MIT"
stars: 51
language: "TypeScript"
created: "2026-09-16"
updated: "2026-12-23"
forks: 21
open_issues: 2
commits_30d: 20
commit_cadence: "daily"
commits_90d: 69
size_kb: 955
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2132105960273408305"]
fetched_at: "2026-12-27T02:33:49.770037+00:00"
---

# pi-typesafe

## 出来ること

- Pi拡張として、Jevに分類・トリアージ・比較・採点などの構造化された判定を依頼する `typesafe_evaluate` ツール、ターミナルから試せる `/typesafe test` と `/typesafe playground`、他の拡張向けの型付きAPIを提供します。選択肢判定、順序尺度での採点、真偽の確率判定を扱います。

## 目的・背景

- 複数の候補や独立した判定をJevにまとめて依頼し、結果を確率や信頼度として扱うためのPi拡張です。READMEは、信頼度が正しさの証明や行動許可ではないこと、複数段階の推論や複数の判断を混ぜた単一質問には向かないことを説明しています。

## 依存関係

- README記載の利用条件はPi 0.85以上とNode.js 22.19以上です。Bunでも動作すると記載されています。Jevや他の対応バックエンドを使うにはAPIキーが必要です。

## 実行条件

- Pi内で `pi install npm:pi-typesafe` により導入し、`/typesafe login` でバックエンドのAPIキーを設定します。`/typesafe enable` はデータ通知の確認後にそのセッションでエージェントからのツール呼び出しを有効化します。CIやスクリプトでは `TYPESAFE_API_KEY` を設定できます。READMEにはOMP 19.4.1向けの別の導入手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-typesafe` で導入。 2. Pi内で `/typesafe login` を実行し、console.typesafe.aiで取得したキーを入力。 3. `/typesafe test` でサンプルを試す。 4. データ通知を確認して `/typesafe enable` を実行。

## 変更履歴

- 2026-12-27: 初回登録
