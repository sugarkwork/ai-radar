---
name: "Base Models Library (GGUF)"
genre: "other"
url: "https://huggingface.co/Belluxx/base-models-lib"
model: "Belluxx/base-models-lib"
license: "other"
flags: ["unverified"]
risk_notes: "収録モデルごとにライセンスが異なる。配布ページの一覧と各モデルフォルダー内のライセンスを個別に確認して利用条件を判断する必要がある。"
downloads: 97281
likes: 6
created: "2026-12-06"
updated: "2026-12-17"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131706585613308198"]
fetched_at: "2026-12-27T10:18:47Z"
---

# Base Models Library (GGUF)

## 出来ること

- ベース（事前学習済み・非指示調整）言語モデルのGGUF版を一覧から探し、BF16またはQ8_0形式を利用できる。ページにはモデル名、パラメータ数、コンテキスト長、ライセンス表記、各形式のファイルサイズが掲載されている。

## 目的・背景

- 配布ページの説明では、研究用途以外の需要が少なく見つけにくいベースモデルのGGUF版を集約する目的としている。

## 収録ファイル

- ページのモデル一覧には複数の提供元・モデル系列が掲載され、BF16とQ8_0のファイルへのリンクがある。配布者は、全ファイルを同じllama.cppバージョン（4f96610）で変換し、モデルごとのフォルダーに元モデルのライセンスを含めていると説明している。

## 実行条件

- ページにはllama.cpp、vLLM、Ollamaなどでの利用例がある。ファイルサイズはモデルにより大きく異なるため、必要なストレージや実行可能なハードウェアは対象モデルと実行環境に応じて確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ページ掲載例では、llama.cppで `llama serve -hf Belluxx/base-models-lib:Q8_0` または `llama cli -hf Belluxx/base-models-lib:Q8_0` を実行する。対象モデルや量子化形式に合わせてページのファイル一覧と各モデルの条件を確認する。

## 変更履歴

- 2026-12-27: 初回登録
