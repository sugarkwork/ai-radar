---
name: "Open Deep Research"
genre: "agent-framework"
url: "https://github.com/dzhng/deep-research"
repo: "dzhng/deep-research"
license: "MIT"
stars: 19933
language: "TypeScript"
created: "2025-02-04"
updated: "2026-04-11"
forks: 2008
open_issues: 93
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 74
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/DivyanshT91162/status/2125833973205270704"]
fetched_at: "2026-11-26T09:21:31.595952+00:00"
---

# Open Deep Research

> 出典の確認日時: 2026-11-26 09:20 UTC ～ 2026-11-26 09:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 調査テーマとbreadth（幅）、depth（深さ）を入力し、検索クエリの生成、検索結果の処理、追加の調査方向の生成を反復します。複数の検索と結果処理を並行して進め、調査結果と出典を含むMarkdownレポートを生成します。READMEの説明に基づく機能で、独立した動作検証はしていません。

## 目的・背景

- READMEでは、深掘り調査エージェントの実装を簡潔に保ち、理解・拡張しやすくすることを目標としています。

## 依存関係

- README記載の要件はNode.js環境、Firecrawl API（検索・コンテンツ抽出用）、OpenAI API（o3 mini用）です。Firecrawlはセルフホスト構成、LLMはローカルサーバーやカスタムのOpenAI互換エンドポイントも設定できます。

## 実行条件

- READMEでは、環境変数にFirecrawlとOpenAIのAPIキーを設定して `npm install` 後に `npm start` を実行する手順を案内しています。Dockerでの起動手順も記載されています。breadthの推奨値は3〜10（既定4）、depthの推奨値は1〜5（既定2）です。Firecrawlの無料利用ではレート制限エラーが起きる場合があり、READMEはその場合に並列数を1へ下げる方法を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得して依存関係をインストールし、`.env.local` にFirecrawlとOpenAIのキーを設定して `npm start` を実行します。調査テーマ、breadth、depth、追加質問への回答を入力すると、結果が `report.md` または `answer.md` に保存されます。

## 変更履歴

- 2026-12-05: 初回登録
