---
name: "Jev X Sentiment Analysis"
genre: "finance-quant"
url: "https://github.com/brainstormity/Jev-X-Sentiment-Analysis"
repo: "brainstormity/Jev-X-Sentiment-Analysis"
license: "MIT"
stars: 244
language: "Python"
created: "2026-09-19"
updated: "2026-10-21"
forks: 49
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 488
archived: false
flags: ["unverified"]
risk_notes: "README記載の分析精度、コスト、キャッシュによる節約効果、判断カードの実用性は独立検証されていません。売買は自動実行しないとREADMEに記載されています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123046207379427737"]
fetched_at: "2026-12-24T06:25:36.160805+00:00"
---

# Jev X Sentiment Analysis

## 出来ること

- READMEによると、暗号資産のシンボルと分析対象の投稿数（50〜1,000件）を指定し、市場データ、資金調達率、建玉、投稿の統計的特徴をまとめてJev System Oneに評価させるWebターミナルです。判断カードには売買アクション、信頼度、エントリー範囲、損切り・目標水準などを表示すると説明されています。取引は自動実行せず、利用者が判断して手動で行う設計とREADMEに記載されています。

## 目的・背景

- READMEは、数百件の投稿をそのままLLMに渡すとトークン予算を超えたり遅延が生じたりするという課題に対し、Pythonによる統計処理、SQLiteでの重複排除、Jev System Oneによる評価を組み合わせる構成を説明しています。コスト削減や判断の有効性はREADMEの説明であり、独立した検証結果は確認できていません。

## 依存関係

- README記載の主要サービス・ライブラリは、TypeSafe AIの`typesafe-sdk`、TwitterAPI.io、CCXT、Kraken／Kraken Futures、FastAPI、SQLiteです。依存パッケージは`requirements.txt`からインストールする手順が示されています。TypeSafe AIとTwitterAPI.ioのAPIキーが必要とされています。

## 実行条件

- READMEの前提条件はPython 3.12以上、TypeSafe AI APIキー、TwitterAPI.io APIキーです。仮想環境を作成して`pip install -r requirements.txt`を実行し、`uvicorn app.main:app --reload --port 8000`で起動する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneしてプロジェクトディレクトリへ移動します。2. Python仮想環境を作成・有効化し、`pip install -r requirements.txt`を実行します。3. ルートに`.env`を作成し、`TYPESAFE_API_KEY`と`TWITTER_API_KEY`を設定します。4. `uvicorn app.main:app --reload --port 8000`で起動します。5. Web画面で暗号資産シンボルと投稿数を選び、表示された市場・センチメント情報とJevの判断を確認します。READMEは手順を示していますが、ここでの実行確認はありません。

## 変更履歴

- 2026-12-24: 初回登録
