---
name: "TML-d24-varloop-research"
genre: "other"
url: "https://huggingface.co/thinkingmachines/TML-d24-varloop-research"
model: "thinkingmachines/TML-d24-varloop-research"
license: "apache-2.0"
downloads: 20394
likes: 141
created: "2026-11-18"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "モデルカードは英語と一般的な多言語対応を記載していますが、具体的な対応言語の範囲や日本語の性能は明記していません。評価結果は作者による報告で、独立実測ではありません。作者は本モデルを研究用として公開し、本番・ユーザー向け用途には推奨していません。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124323508859572285"]
fetched_at: "2026-12-26T18:43:40Z"
---

# TML-d24-varloop-research

## 出来ること

- テキストと画像を入力し、テキストを生成するマルチモーダル研究モデルです。24層decoder-only transformerの疎なMoE構成で、中間12層は重みを共有し、推論時にループ回数を選べます。モデルカードにTransformers、vLLM、SGLangなどでのローカル推論例があります。

## 目的・背景

- Thinking Machines Labは、同じ重みでループ回数を変え、追加のループ計算がモデル内部の計算や能力に与える影響を研究しやすくする目的で公開したと説明しています。モデルカードでは研究用モデルとして扱い、本番・ユーザー向け用途への展開を推奨していません。

## 収録ファイル

- モデルカードによると、単一チェックポイントは約20GBで、expert層はNVFP4、最後の4層はMXFP8、残りの重みはBF16です。

## 実行条件

- 作者記載の条件は、単一マシンでGPUメモリまたは統合メモリが32GB以上です。例として32GB以上のNVIDIA GPUやApple silicon搭載機が挙げられています。Transformers、SGLang、vLLMなどのローカル推論フレームワークに対応すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはTransformersのpipelineおよびAutoProcessor/AutoModelForMultimodalLMのコード例、vLLMやSGLangの起動例があります。Transformersでは`pipeline("image-text-to-text", model="thinkingmachines/TML-d24-varloop-research")`を使う例が掲載されています。掲載手順の実行確認はしていません。

## 変更履歴

- 2026-12-26: 初回登録
