---
name: "laiaric-open"
genre: "agent-framework"
url: "https://huggingface.co/xeditai/laiaric-open"
model: "xeditai/laiaric-open"
license: "apache-2.0"
downloads: 1261
likes: 4
created: "2026-11-29"
updated: "2026-12-05"
flags: ["unverified"]
risk_notes: "300文書の評価結果とRTX 3060での速度はモデル作者の報告であり、独立検証や再現性は未確認。実用上の性能も未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2127143562160554328"]
fetched_at: "2026-12-15T08:17:01Z"
---

# laiaric-open

## 出来ること

- モデルカードでは、テキストとJSON Schemaを入力し、指定された形式のJSONを生成するモデルと説明されている。入力に値がなければnullを出力する設計で、画像入力には対応しないと記載。作者は、抽出値を原文に基づかせ、各フィールドに根拠となる原文を出力すると説明している。

## 目的・背景

- 作者は、ソフトウェア開発やエージェントのワークフローで、ログ、障害情報、仕様などから必要な情報を構造化する用途を想定している。モデルカード記載の300文書ベンチマークでは、作者報告としてNuExtract3-Q8_0に対するField Exact F1が0.9459から0.9739、Null Recallが0.9036から0.9639に上昇。独立検証の結果ではない。

## 収録ファイル

- モデルカードにはBF16（7.9 GB）、Q8_0（4.2 GB）、Q4_K_M（2.6 GB）の量子化版が記載されている。GGUF版は別リポジトリ xeditai/laiaric-open-GGUF にあるとの案内。

## 実行条件

- モデルカードにはTransformersでの実行例としてPyTorch、AutoTokenizer、AutoModelForImageTextToTextを使用し、torch_dtype=torch.bfloat16、device_map="auto"でモデルを読み込む手順がある。GGUFはllama.cpp、またはOllamaでの設定例も記載。対応自然言語、必要な最低メモリ、対応OSはモデルカードで確認できず不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのTransformers例では、JSON Schemaと抽出対象テキストをJSONにまとめてプロンプトにし、tokenizerのチャットテンプレートを適用して生成する。GGUFではllama-serverにモデルファイルを指定して起動する例、OllamaではModelfileを作成してollama createとollama runを実行する例がある。

## 変更履歴

- 2026-12-15: 初回登録
