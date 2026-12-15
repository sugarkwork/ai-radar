---
name: "Cyber-Frost-35B-FP8"
genre: "other"
url: "https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B-FP8"
model: "Blackfrost-AI/Cyber-Frost-35B-FP8"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ベンチマーク結果、性能値、記載されたB300環境での検証状況は配布者の報告であり、独立した再測定はしていません。記載の実行例が現在の各ランタイム・ハードウェア構成で再現するかは未確認です。"
downloads: 1551
likes: 12
created: "2026-12-04"
updated: "2026-12-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:43:47Z"
---

# Cyber-Frost-35B-FP8

## 出来ること

- 配布者は本モデルをCyber-Frost-35BのBlock-FP8量子化版として説明しています。モデルカードにはTransformers、vLLM、SGLang、Docker Model Runnerでの利用方法が掲載されています。配布者は評価結果と実行速度も報告していますが、これらは独立測定ではありません。

## 目的・背景

- 配布者の投稿は、Qwenが更新したMTPファイルを自身のモデル向けに調整したと述べ、本モデルを含む複数のモデル配布先を案内しています。モデルカードは本モデルをCyber-Frost-35B系列のFP8版と説明しています。

## 収録ファイル

- モデルカードによると、FP8版は33個のshardからなり、ディスクサイズは60.96 GBです。配布ページにはモデルファイルのほか、deployment-kitの起動ガイドや評価資料へのリンクがあります。

## 実行条件

- 配布者の起動ガイドは、FP8版についてvLLMの指定コンテナ、2-way tensor parallel、最大シーケンス長1,048,576を使う構成例を掲載しています。別途、B300（sm_103）で検証したとする記載もあります。必要なGPUメモリや他環境での互換性は構成に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の基本例は `pip install vllm` の後に `vllm serve "Blackfrost-AI/Cyber-Frost-35B-FP8"` を実行します。SGLangの例では `pip install sglang` の後、`python3 -m sglang.launch_server --model-path "Blackfrost-AI/Cyber-Frost-35B-FP8" --host 0.0.0.0 --port 30000` で起動します。詳細なDocker起動例と注意点は配布ページのdeployment-kit/SERVE.mdにあります。

## 変更履歴

- 2026-12-15: 初回登録
