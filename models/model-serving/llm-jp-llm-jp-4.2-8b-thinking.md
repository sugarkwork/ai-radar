---
name: "llm-jp-4.2-8b-thinking"
genre: "model-serving"
url: "https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking"
model: "llm-jp/llm-jp-4.2-8b-thinking"
license: "apache-2.0"
downloads: 82
likes: 11
created: "2026-12-22"
updated: "2026-12-25"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2136598324975382994"]
fetched_at: "2026-12-25T23:15:41Z"
---

# llm-jp-4.2-8b-thinking

## 出来ること

- 日本語・英語のテキスト生成向け8B Denseモデル。公式モデルカードにTransformersでの読み込みと生成、vLLMでのサーバー起動例が掲載されている。チャットテンプレートはOpenAI Harmony形式と互換だが、tokenizerは異なるためモデル付属のものを使う必要がある。

## 目的・背景

- 国立情報学研究所（NII）大規模言語モデル研究開発センターによるLLM-jp-4.2系列のモデル。公式カードによると、事後学習にはSFT、DPO、専門家向けRL、モデルマージ、MOPDを使用。開発者は研究開発モデルとして公開し、本番サービスへの直接利用を想定していないと説明している。

## 収録ファイル

- 指定されたHugging Faceモデルリポジトリでモデルファイル、設定、tokenizerを公開。公式カードからFP8、GGUF、Eagle3ドラフター、およびSFT・DPO・RLデータセットへの関連リンクを確認できる。これらは別リポジトリの配布物であり、本候補の対象には含めない。

## 実行条件

- 公式カードにはTransformersとvLLMによる利用例がある。モデル構成は32層、コンテキスト長65,536 tokens、総パラメータ数8,590,200,832、カード表示のtensor typeはBF16。具体的な最小GPUメモリなどの要件はカードに明記されていない。

対応言語: 公式モデルページの対応言語タグは英語・日本語。（出典: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking）
日本語対応: 日本語タグが付与され、評価ベンチマークにも日本語項目が含まれる。（出典: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking）

## 使い方

- TransformersではAutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedで読み込み、tokenizer.apply_chat_templateで入力を整形してmodel.generateを実行する例が掲載されている。vLLMでは `vllm serve llm-jp/llm-jp-4.2-8b-thinking` で起動する例がある。

## 変更履歴

- 2026-12-25: 初回登録
