---
name: "Qwen3.8-Flash-Next"
genre: "other"
url: "https://huggingface.co/Qwen/Qwen3.8-Flash-Next"
model: "Qwen/Qwen3.8-Flash-Next"
license: "other"
downloads: 175251
likes: 7552
created: "2026-08-24"
updated: "2026-11-07"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:12:03Z"
---

# Qwen3.8-Flash-Next

## 出来ること

- Qwen公式モデルカードによると、テキスト入出力に加えてVision Encoderを備える因果言語モデル。Transformersの画像・テキスト入力例が掲載され、vLLM、SGLang、TokenSpeedなどの推論環境との互換性が記載されている。長文脈処理、エージェント用途、画像を含む入力に関する機能説明とベンチマークは公式資料の記載であり、個別環境での性能を保証するものではない。

## 目的・背景

- Qwen公式は、Qwen4を見据えた実験的なアーキテクチャのプレビューとして公開したと説明。Qwen Sparse Attention、Gated Residual、N-gram Embeddingなどを導入したとしている。

## 収録ファイル

- 公式配布ページには、Hugging Face Transformers形式のモデル重みと設定ファイルが収録されていると記載。

## 実行条件

- 公式モデルカードには125Bパラメータ（6B活性化）に加えて51BのN-gram embeddingと4B MTPとの記載がある。コンテキスト長はネイティブ262,144トークン、最大1,000,000トークンまで拡張可能とされる。必要メモリや投稿者のGPU構成での再現性は公式ページから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式の例ではTransformers利用時に`transformers`と`accelerate`を導入し、`pipeline("image-text-to-text", model="Qwen/Qwen3.8-Flash-Next")`または`AutoProcessor`と`AutoModelForMultimodalLM`から読み込む。vLLMの例は`vllm serve "Qwen/Qwen3.8-Flash-Next"`。推論効率や互換性はフレームワークによって異なると公式が注意している。

## 変更履歴

- 2026-12-27: 初回登録
