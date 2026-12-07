---
name: "PAN 2"
genre: "video-gen"
url: "https://github.com/ifm-ai/PAN2"
repo: "ifm-ai/PAN2"
license: "Apache-2.0"
stars: 131
language: "Python"
created: "2026-11-05"
updated: "2026-11-05"
forks: 15
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 25474
archived: false
flags: []
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2120850602246746289"]
fetched_at: "2026-12-07T03:53:45.474291+00:00"
---

# PAN 2

## 出来ること

- READMEでは、現在の観測（任意の画像とテキスト）とテキストで記述した行動をもとに、最大20秒の動画として世界の変化をシミュレートする汎用世界モデルと説明されている。リポジトリには知覚推論バックボーンの学習コード、推論コード、概念推論器のプロンプトとエージェントスキルが含まれる。

## 目的・背景

- READMEによると、PAN 2は「Critique of World Models」で形式化された Generative Latent Prediction（GLP）アーキテクチャに従い、大規模言語モデルによる概念推論と潜在拡散モデルによる知覚推論を組み合わせる。

## 依存関係

- Quickstartでは、Python 3.14、PyTorch 2.12.1、torchvision 0.27.1、FlashAttention 4、quack-kernels、requirements.txtに記載されたパッケージを使う手順が示されている。学習用テキストエンコーダーとしてQwen3.5-9B、データエンコードと推論用VAEとしてWan2.2-TI2V-5B-Diffusersの取得例がある。

## 実行条件

- READMEのQuickstartは29Bモデルの単一ノードでのデバッグ学習を例にし、H200利用者には別のセットアップガイドを案内している。学習には事前計算した潜在表現をローカルディスクから読むデータとYAML設定を用意する。推論は単一ノードでGPUごとにワーカーを起動する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに沿って、環境を作成して依存パッケージを導入し、Qwen3.5-9BとWan2.2-TI2V-5B-Diffusersを取得する。Wan 2.2 VAEで動画クリップをエンコードしてCSV等を準備し、YAMLのdataパスを設定してscripts/pretrain.shまたはscripts/sft.shを起動する。生成はinference/inference.shにチェックポイントと出力先を渡して実行する。推論用に配布済みDiffusers形式の重みを使う場合、READMEはscripts/convert_checkpoint.py to-nativeで変換してから渡す手順も示している。

## 変更履歴

- 2026-12-07: 初回登録
