---
name: "Blackfrost-AI/Cyber-Frost-35B"
genre: "model-serving"
url: "https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B"
model: "Blackfrost-AI/Cyber-Frost-35B"
license: "apache-2.0"
downloads: 3122
likes: 479
created: "2026-12-04"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "評価値・速度・更新の性能効果は配布者の報告であり、独立検証していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:43:48Z"
---

# Blackfrost-AI/Cyber-Frost-35B

## 出来ること

- Qwen4-35B-A3Bをベースにした画像・テキスト入力対応のモデルとして公開され、Transformers、vLLM、SGLangから利用する例がある。配布者はサイバーセキュリティ研究・防御エンジニアリング等を用途に挙げる。性能や用途適性の記述は配布者の説明。

## 目的・背景

- 配布者はQwen4-35B-A3Bから派生させ、Domain Weight Modificationと「Zero-Gemini xhigh Cyber-Heal」を適用したと説明する。2026-12-07にQwen4-35B-A3Bの更新版MTP重みを反映したと記録し、メインモデル等の重みは変更していないと述べている。

## 収録ファイル

- モデルカードのファイル一覧ではBF16重みが33シャードで公開され、LICENSE、README.md、README-tokenizer.md、SHA256SUMS、設定・前処理ファイル等も掲載されている。モデルカードには複製用レシピ、配備キット、評価資料、DFlash2ドラフターへの案内もある。

## 実行条件

- 掲載例ではTransformersのpipelineまたはAutoProcessor/AutoModelForMultimodalLM、vLLM、SGLangを使用する。配布者の評価条件はNVIDIA B300とvllm/vllm-openai:qwen4、TP=4、1Mコンテキスト等。配布者はBF16で重み約113.65 GB、TP=4時GPU重み約67 GiBと記載。必要な実機構成は配備設定や利用方法に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例：Transformersでは`pip install -U transformers accelerate`の後、`pipeline("image-text-to-text", model="Blackfrost-AI/Cyber-Frost-35B")`を利用する。vLLMでは`pip install vllm`、`vllm serve "Blackfrost-AI/Cyber-Frost-35B"`で起動し、例示されたOpenAI互換APIへリクエストする。SGLangの起動例も同カードに掲載。これらは配布者が提示する手順で、ここでは実機実行していない。

## 変更履歴

- 2026-12-15: 初回登録
