---
name: "Neo-Flash-Base"
genre: "other"
url: "https://huggingface.co/arcee-ai/Neo-Flash-Base"
model: "arcee-ai/Neo-Flash-Base"
license: "other"
flags: ["unverified"]
risk_notes: "投稿本文の206B・稼働4.07B・65兆トークンはNeo-Lite-Baseの説明であり、対象のNeo-Flash-Baseの仕様ではない。対象モデルのBF16重みは約852GB、公式カードで示すBF16読み込み構成の確認環境はNVIDIA GB300 4基・Python 3.12・CUDA 13.0。実機での独立検証は未確認。"
downloads: 0
likes: 68
created: "2027-01-01"
updated: "2027-01-01"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2139176529603203386"]
fetched_at: "2027-01-02T09:16:15Z"
---

# Neo-Flash-Base

## 出来ること

- 公式モデルカードでは、テキスト補完とファインチューニング向けのベースモデルとして案内されている。指示学習済みではないため、チャットテンプレートを使わずプレーンテキストのプロンプトを送る手順が記載されている。生成文には誤りや学習データ由来の偏りが含まれる可能性があるとカードに記載。

## 目的・背景

- Arcee AIの第2世代事前学習モデルの一つ。公式カードによれば、総パラメータ426Bの疎なMoEモデルで、48層を層ループにより実効96層としている。18兆トークンで学習し、うち最後の7.5兆トークンで層ループを有効にしたと説明されている。これらは提供者による説明で、独立した実測結果ではない。

## 収録ファイル

- BF16重みと、vLLMの4-way expert parallelism向けにパックされた重みが案内されている。公式カードの概算ダウンロード容量はBF16が852GB、Prepacked EP4が340GB。

## 実行条件

- 公式カードのBF16読み込み構成はNVIDIA GB300 GPU 4基、Python 3.12、CUDA 13.0でテストしたと記載。TritonにはCコンパイラとPython開発ヘッダーも必要。依存パッケージの例はtorch 2.14.0、transformers 5.27.1、accelerate 1.16.0、safetensors 0.8.0。Prepacked EP4の例はvLLMの指定Dockerイメージと4-way expert parallelismを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順では、使用する重み形式を選び、Hugging Face CLIで該当ファイルを取得してから、TransformersまたはvLLMで読み込む。BF16のTransformers例ではモデルとトークナイザーをロードし、プレーンテキストのプロンプトを生成処理へ渡す。Prepacked EP4の例ではvLLMサーバーを起動し、OpenAI互換の completions API にプレーンテキストを送る。

## 変更履歴

- 2027-01-02: 初回登録
