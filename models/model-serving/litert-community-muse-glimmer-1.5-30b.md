---
name: "Muse Glimmer 1.5 30B (LiteRT-LM)"
genre: "model-serving"
url: "https://huggingface.co/litert-community/Muse-Glimmer-1.5-30B"
model: "litert-community/Muse-Glimmer-1.5-30B"
license: "apache-2.0"
downloads: 4299
likes: 7
created: "2026-12-19"
updated: "2026-12-21"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2138838189263421840"]
fetched_at: "2027-01-01T19:47:05Z"
---

# Muse Glimmer 1.5 30B (LiteRT-LM)

## 出来ること

- 公式リポジトリは、29.6Bのdense multimodalモデルをLiteRT-LMでローカル推論するための単一`.litertlm`ファイルを配布しています。テキストと画像入力、チャットおよびツール用テンプレートを含み、ローカルサーバーからOpenAI互換クライアントへ接続する手順も記載されています。モデルの能力や品質に関する説明は配布者・著者によるものです。

## 目的・背景

- Muse Glimmer 1.5をWindows、Linux、macOSでLiteRT-LMから利用するためのパッケージです。公式リポジトリは、重み、画像エンコーダー、tokenizer、テンプレートを16.5 GiBの単一ファイルに収録すると説明しています。

## 収録ファイル

- `muse-glimmer-1.5-30b.litertlm`（Meta QAD INT4、FP16 activations）。リポジトリの記載サイズは16.5 GiB。画像エンコーダー、tokenizer、chat/tool templatesも含むとされています。

## 実行条件

- LiteRT-LM nightly 0.22.0.dev20261219以降が必要。NVIDIA RTXでは`ai-edge-litert-sdk-nvidia-nightly` 2.6.0.dev20261219以降も必要で、TensorRT RTXを利用します。Apple SiliconではLiteRT-LMのGPU backendを指定します。公式リポジトリはRTX 4090向けの4K–8K時GPUメモリを14.4 GiBと記載し、配布者記事はRTX 4090で4K時14.4 GiB、55.6 tok/sを測定したと報告しています。これらの測定値は記事の試験条件に基づく配布者の報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- NVIDIA RTXでは、LiteRT-LM nightlyとNVIDIA pluginを導入し、`litert-lm import --from-huggingface-repo=litert-community/Muse-Glimmer-1.5-30B muse-glimmer-1.5-30b.litertlm muse15`で取り込み、`litert-lm run muse15 --backend=npu`で起動します。Apple Siliconでは`--backend=gpu --vision-backend=gpu`を指定します。ローカルAPIサーバーはbackendを設定して`litert-lm serve`で起動し、`http://127.0.0.1:9379/v1`から接続する手順が示されています。

## 変更履歴

- 2027-01-01: 初回登録
