---
name: "NousResearch Hermes 4 14B"
genre: "coding-agent"
url: "https://huggingface.co/NousResearch/Hermes-4-14B"
model: "NousResearch/Hermes-4-14B"
license: "apache-2.0"
downloads: 3809
likes: 221
created: "2025-08-30"
updated: "2026-01-09"
flags: ["unverified"]
risk_notes: "低拒否率や用途適性に関する効果はモデル作者の主張であり、ここでは独立実測を確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SolhawkGo/status/2131252624481734719"]
fetched_at: "2026-12-27T21:15:56Z"
---

# NousResearch Hermes 4 14B

## 出来ること

- Qwen 3 14Bを基盤とするテキスト生成モデル。公式モデルカードはhybrid reasoning、ChatML、function/tool calling、JSONなどの構造化出力に対応すると説明し、数学・コード・STEM・創作などの改善を主張している。機能説明と作者による効果の主張を含み、独立実測ではない。

## 目的・背景

- Nous Researchは、推論と非推論のデータを使ったHermes 4のポストトレーニング、推論モードと操縦性の改善をモデルカードで説明している。投稿者はHermes 4を低拒否率でコーディングやエージェントに使える14Bモデルとして紹介している。

## 収録ファイル

- 対象リポジトリにはBF16のSafetensorsモデルが掲載されている。モデルカードは別のFP8版およびLM StudioチームによるGGUF版にも言及するが、それらは本登録対象のリポジトリとは別の配布物。

## 実行条件

- モデルカードはTransformers例でtransformers、accelerate、PyTorchを使い、vLLMまたはSGLangでサーバーを起動する手順を掲載している。必要なGPUメモリや対応OSの具体的な最小要件はモデルカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- TransformersではAutoTokenizerとAutoModelForCausalLMでモデルを読み込み、tokenizer.apply_chat_templateでメッセージを整形してgenerateを実行する。公式例の推奨サンプリング値はtemperature=0.6、top_p=0.95、top_k=20。vLLMでは `vllm serve "NousResearch/Hermes-4-14B"` で起動し、ローカルのOpenAI互換 `/v1/chat/completions` にリクエストする例がある。

## 変更履歴

- 2026-12-27: 初回登録
