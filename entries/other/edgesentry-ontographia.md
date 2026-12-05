---
name: "Ontographia"
genre: "other"
url: "https://github.com/edgesentry/ontographia"
repo: "edgesentry/ontographia"
license: "Apache-2.0"
stars: 40
language: "Python"
created: "2026-08-29"
updated: "2026-11-23"
forks: 3
open_issues: 20
commits_30d: 43
commit_cadence: "daily"
commits_90d: 100
size_kb: 2459
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/legoboku/status/2124775336676340020"]
fetched_at: "2026-11-23T12:18:54.113112+00:00"
---

# Ontographia

> 出典の確認日時: 2026-11-23 12:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- オントロジー定義とIntent JSONからCypher 25とパラメータを生成します。READMEによると、LLMまたは人がIntentを作成し、Rustコアがオントロジーに対して検証した後、クエリを出力します。Cypherをモデルに直接書かせる設計ではありません。

## 目的・背景

- オントロジーに基づいてIntentを検証し、決定的にCypherを生成する仕組みとして紹介されています。

## 依存関係

- READMEにはCLI、Rust、Python、Go、ブラウザ向けWASM、Neo4j連携のドキュメント案内があります。詳細な依存関係はREADME本文では確認できません。

## 実行条件

- READMEはPythonパッケージのインストール例とCLI実行例を掲載しています。LLM層、MCPサーバー、CLIはオプションとして案内され、LLM層とMCPサーバーは実験的と記載されています。詳しい環境条件はリンク先ドキュメントを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例: `pip install ontographia` の後、`otg build --ontology examples/manufacturing.native.yaml --intent examples/sample_intent.json --json` を実行します。

## 変更履歴

- 2026-12-05: 初回登録
