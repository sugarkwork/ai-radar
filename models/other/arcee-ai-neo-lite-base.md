---
name: "Neo-Lite-Base"
genre: "other"
url: "https://huggingface.co/arcee-ai/Neo-Lite-Base"
model: "arcee-ai/Neo-Lite-Base"
license: "other"
flags: ["unverified"]
risk_notes: "利用には大容量の重みが必要。公式記載のBF16版は約413 GB、EP4版は約215 GB。公式のTransformers設定はPython 3.12とCUDA 13.0を使い、4基のNVIDIA GB300 GPUでテストしたとされる。これらは配布者の記載であり、独立した実機検証ではない。"
downloads: 0
likes: 68
created: "2027-01-01"
updated: "2027-01-01"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2139176529603203386"]
fetched_at: "2027-01-02T09:15:54+00:00"
---

# Neo-Lite-Base

## 出来ること

- テキスト補完とファインチューニング向けの事前学習済みベースモデル。指示学習はされていないため、公式カードはチャットテンプレートを使わずプレーンテキストのプロンプトを使うよう案内している。生成文には誤りや学習データ由来の偏りが含まれる場合がある。

## 目的・背景

- Arcee AIの第2世代事前学習モデル群「Neo」の一つ。公式モデルカードによると、総パラメータ数206B、トークンごとの稼働パラメータ数4.07B、コンテキスト長524,288トークン。学習には65兆トークンを使用したとArceeが説明している。

## 収録ファイル

- 重み形式はBF16（約413 GB）と、4-way expert parallel inference向けのprepacked EP4（約215 GB）。公式カードはどちらか一方の形式を選んで取得する手順を掲載している。

## 実行条件

- 公式カードのTransformers設定はPython 3.12、CUDA 13.0向けのPyTorchとTransformers等を指定し、4基のNVIDIA GB300 GPUでテストしたと記載。vLLM例も掲載され、4-way expert parallelを使用する。公式カードに記載された試験環境での結果であり、他のGPU構成での動作条件はこの情報だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging FaceからBF16版またはEP4版を取得し、公式例に沿ってTransformersまたはvLLMで読み込む。TransformersではtokenizerとAutoModelForCausalLMを使い、プレーンテキストのプロンプトを入力して生成する。公式カードにはvLLMでのサーバー起動例と、localhostの/v1/completionsへリクエストする例もある。trust_remote_codeを指定する例があるため、利用時は取得コードを確認すること。

## 変更履歴

- 2027-01-02: 初回登録
