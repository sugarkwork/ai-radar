---
name: "gpt-oss-20b"
genre: "other"
url: "https://huggingface.co/openai/gpt-oss-20b"
model: "openai/gpt-oss-20b"
license: "apache-2.0"
downloads: 4795273
likes: 5378
created: "2025-08-04"
updated: "2025-08-26"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:32:53Z"
---

# gpt-oss-20b

## 出来ること

- OpenAIのモデルカードは、gpt-oss-20bをローカルまたは特化用途向けのオープンウェイトモデルと説明し、推論、ツール利用、構造化出力などの用途を挙げています。投稿者はこのモデルを「複雑な論理推理」向けに分類しています。

## 目的・背景

- 投稿者がまとめたローカルAIモデル一覧の一項目。家や個人用ワークステーション向けとして挙げられ、投稿者の説明では論理推理用途です。モデルの能力や投稿に記載されたPC構成での実用性を独立に実測したものではありません。

## 収録ファイル

- Hugging Face上のOpenAI公式リポジトリにgpt-oss-20bのモデルファイルがあります。Apache-2.0ライセンス表記を確認しました。

## 実行条件

- モデルカードはMXFP4量子化済み重みについて、gpt-oss-20bが16GBのメモリ内で動作すると説明しています。これは公式資料の説明であり、特定のPC構成、コンテキスト長、速度を保証する実測値ではありません。Transformers、vLLM、SGLangなどの利用例が掲載されています。Transformers例ではtransformers、kernels、torch等の導入が案内されています。

対応言語: 公式モデルカードで自然言語の対応言語一覧または機能別の言語対応範囲を確認できず、不明。（出典: https://huggingface.co/openai/gpt-oss-20b）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードにはTransformersのpipelineで`openai/gpt-oss-20b`を読み込んでテキスト生成する例と、vLLMで`vllm serve "openai/gpt-oss-20b"`を起動する例があります。Transformersのチャットテンプレート利用時はHarmony形式が適用されます。`model.generate`を直接使う場合はHarmony形式を適用する必要があります。

## 変更履歴

- 2026-12-27: 初回登録
