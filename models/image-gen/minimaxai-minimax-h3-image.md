---
name: "MiniMax-H3-Image"
genre: "image-gen"
url: "https://huggingface.co/MiniMaxAI/MiniMax-H3-Image"
model: "MiniMaxAI/MiniMax-H3-Image"
license: "other"
downloads: 1068817
likes: 1655
created: "2026-11-03"
updated: "2026-11-16"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2120776865199558916"]
fetched_at: "2026-12-15T07:54:40.770274+00:00"
---

# MiniMax-H3-Image

## 出来ること

- 公式モデルカードは、テキストからの画像生成と、1枚以上の参照画像を使った画像編集に対応すると説明しています。参照画像は最大16枚で、約4–20MPの画像を扱い、約16MPで最良の結果を得られるとしています。高い指示追従性や出力品質に関する記述は配布者の説明です。

## 目的・背景

- MiniMax H3ファミリーの画像生成・編集モデルとして公開されています。モデルカードによれば、H3のテキストエンコーダー、画像VAE、拡散トランスフォーマーを使用し、音声系統を除いたH3-Base設計です。

## 収録ファイル

- 公式カードに記載の構成は transformer、vae、tokenizer、processor、model_index.json、pdd_config.json、pdd_fused_heads.safetensors です。テキストエンコーダー本体はこのリポジトリに含まれず、MiniMaxAI/MiniMax-H3から取得します。公式カード記載のモデル構成サイズは68.65 GBで、別途テキストエンコーダーが必要です。

## 実行条件

- 公式カードのローカル実行例はSGLangサーバーを使用し、モデル本体とMiniMax-H3のtext_encoderをダウンロードします。モデルカード掲載の構成はDiTがBF16、VAEがFP32で、モデル本体は大容量です。必要GPUメモリなどの具体的なハードウェア要件は、確認したカード記載範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの基本手順は、`hf download MiniMaxAI/MiniMax-H3-Image` と `hf download MiniMaxAI/MiniMax-H3 --include "text_encoder/*"` でモデルとテキストエンコーダーを取得することです。SGLangでサーバーを起動し、カード掲載の例ではテキスト生成に `/v1/images/generations`、画像編集に `/v1/images/edits` を使います。生成例ではサイズを `WIDTHxHEIGHT` で指定し、推論ステップ数は省略または6、guidance_scaleは省略または1とされています。公式カードは英語で詳細な画像説明を入力することを推奨し、他言語の短いプロンプトを詳細化する場合はMiniMax APIのH3-Image-Context-IRを使う手順も示しています。

## 変更履歴

- 2026-12-15: 初回登録
