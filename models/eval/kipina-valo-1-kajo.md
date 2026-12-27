---
name: "Valo-1-Kajo"
genre: "eval"
url: "https://huggingface.co/Kipina/Valo-1-Kajo"
model: "Kipina/Valo-1-Kajo"
license: "apache-2.0"
downloads: 289
likes: 2
created: "2026-12-11"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "モデルカードは英語のみ対応と記載し、出力は短く一貫しないことが多く、事実として扱わないよう注意している。投稿の「5億トークンを8分で学習」「RTX 5060 Ti 1枚」はモデルカード上の作者の報告であり、独立実測ではない。投稿の「1日に何十回も実験できる」は一般化できる実測根拠を確認できないため、掲載情報としては扱わない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131775583788896571"]
fetched_at: "2026-12-27T08:28:18.155095+00:00"
---

# Valo-1-Kajo

## 出来ること

- Transformersで読み込み、テキスト生成に利用できる。モデルカードの例では入力「Plants need water and」に対し、最大3トークンを決定的に生成する。モデルカード記載のゼロショット評価値はHellaSwag 27.91、ARC-Easy 30.51、ARC-Challenge 22.87、PIQA 54.73。

## 目的・背景

- 作者は、100万未満のパラメータ数で短時間・低コストの学習を行い、データと学習スケジュールの工夫でOpen SLM Leaderboard上の性能を調べることを目的として説明している。モデルカードは、5億トークンをRTX 5060 Ti 1枚で8分間学習したと報告している。この学習条件と時間は作者の記載であり、独立検証済みの結果ではない。

## 収録ファイル

- Hugging Face上のSafetensors形式モデル。モデルカード記載の構成は6層、隠れサイズ112、コンテキスト長1,024トークン。重みファイル内の値は1,062,656個、埋め込みを共有した異なるパラメータ数は990,080。Apache-2.0ライセンス。

## 実行条件

- モデルカードの利用例はPythonのTransformersライブラリとPyTorchテンソルを使用する。GPU・CPUの必要メモリや最低実行環境の要件はモデルカードに明記されていない。

対応言語: 英語のみ（モデルカードの明記）。（出典: https://huggingface.co/Kipina/Valo-1-Kajo）
日本語対応: 日本語対応はモデルカードに記載なし。英語のみとの記載があるため、日本語対応はうたわれていない。（出典: https://huggingface.co/Kipina/Valo-1-Kajo）

## 使い方

- モデルカードの例では、`transformers`から`AutoTokenizer`と`AutoModelForCausalLM`を読み込み、`Kipina/Valo-1-Kajo`を指定してトークナイザーとモデルをロードする。その後、トークナイズした入力を`model.generate`へ渡してテキストを生成する。依存パッケージの導入方法として、Transformersの案内箇所には`pip install -U transformers accelerate`が示されている。

## 変更履歴

- 2026-12-27: 初回登録
