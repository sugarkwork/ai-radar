---
name: "Distilabel"
genre: "other"
url: "https://github.com/argilla-io/distilabel"
repo: "argilla-io/distilabel"
license: "Apache-2.0"
stars: 3503
language: "Python"
created: "2023-10-16"
updated: "2026-12-21"
forks: 275
open_issues: 136
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 612420
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、当初の作者は別プロジェクトへ移り、コミュニティメンバーが次のリリースに向けて保守中。READMEはdevelopブランチを最新修正の参照先として案内している。品質向上、スケーラビリティ、耐障害性などはREADME上の説明であり、独立した実測は確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137337737070186827"]
fetched_at: "2026-12-28T13:19:04.477487+00:00"
---

# Distilabel

## 出来ること

- 合成データの生成とAIフィードバックのためのパイプラインを構築できる。READMEは、分類・情報抽出などの予測NLPや、指示追従・対話生成・評価などの生成AI/LLM用途を挙げている。各種LLMプロバイダーとの統一API連携も説明されている。

## 目的・背景

- READMEでは、研究に基づくデータ生成・評価手法を使い、データ品質を重視したAI開発を支援するフレームワークと説明されている。高品質で多様なデータセットの作成を目標としている。

## 依存関係

- 基本インストールは`pip install distilabel --upgrade`。利用するLLMや処理機能に応じて追加extrasがある。READMEの例では`hf-inference-endpoints` extraを使用する。

## 実行条件

- Python 3.9以上。READMEの例はHugging Face Inference Endpoints用extraをインストールし、InferenceEndpointsLLM、Pipeline、TextGenerationを使ってデータセットから実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 基本導入は`pip install distilabel --upgrade`。README掲載例を実行する場合は、先に`pip install "distilabel[hf-inference-endpoints]" --upgrade`を実行し、InferenceEndpointsLLMを指定したPipelineを作成して`pipeline.run(dataset=dataset)`を呼び出す。

## 変更履歴

- 2026-12-28: 初回登録
