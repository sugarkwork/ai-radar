---
name: "AngelSlim/Hy-MT3-1.8B-2bit"
genre: "other"
url: "https://huggingface.co/AngelSlim/Hy-MT3-1.8B-2bit"
model: "AngelSlim/Hy-MT3-1.8B-2bit"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "この配布物は実パック済みGGUFではなく、BF16のQDQチェックポイントです。作者の手順では、llama.cppのPR #19357のブランチを使ってビルド・変換する必要があり、masterへの未統合状態と説明されています。作者掲載の量子化再現・翻訳品質は独立検証していません。"
downloads: 64
likes: 1
created: "2026-12-17"
updated: "2026-12-17"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2133760438076633421"]
fetched_at: "2026-12-24T13:24:13.302889+00:00"
---

# AngelSlim/Hy-MT3-1.8B-2bit

## 出来ること

- Tencent Hy-MT3-1.8Bを基にした多言語翻訳モデルの2bit量子化QDQチェックポイントです。作者のモデルカードには、重みを4段階の値（ブロックごとのスケール適用）に制約してBF16で保存したものとあり、Q2_0C GGUFへ変換してllama.cppで推論する手順が掲載されています。

## 目的・背景

- 低ビット量子化したHy-MT3-1.8Bの重みを配布し、Q2_0C形式で利用するためのチェックポイントとして公開されています。モデルカードの評価表はHy-MT3技術報告の33言語全対全GEMBA基準値を参照すると説明されています。表の数値は作者掲載情報です。

## 収録ファイル

- モデルカード記載: `model.safetensors`、`config.json`、`generation_config.json`、`tokenizer.json`、`tokenizer_config.json`、`special_tokens_map.json`、`chat_template.jinja`。形式はSafetensors、テンソル型はBF16です。

## 実行条件

- モデルカードの手順では、llama.cppのPR #19357ブランチを取得してビルドし、Hugging Face形式からBF16 GGUFへ変換した後、`llama-quantize`で`Q2_0C`へ量子化します。必要なPython依存関係として`requirements.txt`の導入が記載されています。具体的なハードウェア要件はモデルカードに明記されていません。

対応言語: Hy-MT3はモデルカード上で102言語対応とされ、33言語、5つの中国語少数言語・方言、64の新規言語を列挙。（出典: https://huggingface.co/AngelSlim/Hy-MT3-1.8B-2bit）
日本語対応: 日本語は対応言語一覧に含まれる（ja）。（出典: https://huggingface.co/AngelSlim/Hy-MT3-1.8B-2bit）

## 使い方

- 作者掲載手順の概要: llama.cppをPR #19357のブランチでビルドし、`hf download AngelSlim/Hy-MT3-1.8B-2bit --local-dir model_zoo/Hy-MT3-1.8B-2bit`で取得。`convert_hf_to_gguf.py`を`--outtype bf16`で実行してQDQ GGUFを作り、`llama-quantize`に`Q2_0C`を指定して量子化します。生成したGGUFを`llama-cli`の`--model`に指定して翻訳プロンプトを実行します。モデルカードには、実パック版GGUFを別リポジトリから利用する選択肢も案内されています。

## 変更履歴

- 2026-12-24: 初回登録
