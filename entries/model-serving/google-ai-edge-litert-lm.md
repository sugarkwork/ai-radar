---
name: "LiteRT-LM"
genre: "model-serving"
url: "https://github.com/google-ai-edge/LiteRT-LM"
repo: "google-ai-edge/LiteRT-LM"
license: "Apache-2.0"
stars: 7247
language: "C++"
created: "2025-04-14"
updated: "2026-12-24"
forks: 854
open_issues: 634
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 528168
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135851943947804847"]
fetched_at: "2026-12-24T05:28:13.628084+00:00"
---

# LiteRT-LM

## 出来ること

- LiteRTを使ってLLMを実行するオーケストレーション層です。READMEではAndroid、iOS、Web、デスクトップ、IoTへの対応、GPU・NPUアクセラレーション、画像・音声入力、関数呼び出し、複数モデル系列への対応を説明しています。これらは公式READMEの説明であり、ここでは独立した性能検証を示していません。

## 目的・背景

- Googleは、端末上の生成AIを複数のプラットフォームで実行する用途を掲げています。READMEはChrome、Chromebook Plus、Pixel Watchなどでの利用実績を述べています。

## 依存関係

- READMEのCLI例では、インストールにuvを使用し、モデルをHugging Faceリポジトリから指定しています。例によって必要なモデルや実行環境は異なります。

## 実行条件

- READMEはAndroid、iOS、Web、デスクトップ、IoTを対応先として挙げています。CLIの例はLinux、macOS、Windows、Raspberry Piでの実行を案内しています。モデルやバックエンドごとの詳細なハードウェア要件は、READMEの抜粋には記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Try例では、まず `uv tool install litert-lm` を実行し、続いて `litert-lm run --from-huggingface-repo=google/gemma-3n-E2B-it-litert-lm gemma-3n-E2B-it-int4 --prompt="What is the capital of France?"` を実行します。GPUを使うGemma 4の別例では、`--backend=gpu` と `--speculative-decoding=on` を指定しています。

## 変更履歴

- 2026-12-24: 初回登録
