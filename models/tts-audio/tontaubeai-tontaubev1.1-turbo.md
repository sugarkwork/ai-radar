---
name: "TontaubeV1.1-Turbo"
genre: "tts-audio"
url: "https://huggingface.co/TontaubeAI/TontaubeV1.1-Turbo"
model: "TontaubeAI/TontaubeV1.1-Turbo"
license: "other"
downloads: 163
likes: 3
created: "2026-11-30"
updated: "2026-12-04"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2130561339919642876"]
fetched_at: "2026-12-28T19:17:58Z"
---

# TontaubeV1.1-Turbo

## 出来ること

- テキストから音声をストリーミング生成するTTSモデル。モデルカードでは、音声クローニングと5種類のスタイルスライダーに対応すると説明されている。

## 目的・背景

- TontaubeV1.1系のストリーミング向けモデル。短いテキスト区間ごとに音声を出力する構成と説明されている。速度や品質の数値は配布者の測定値で、この候補について独立した実測は確認していない。

## 収録ファイル

- モデルカード記載では、GPU向けアダプター、量子化アダプター、サンプラー設定、CPU用ファイル群を収録。CPU用フォルダーにはCB0、アダプター、プリセット音声46種などが含まれる。

## 実行条件

- 推論サーバーはPython 3.12が必要。NVIDIA GPU、またはAVX2・FMA・F16C対応のLinux x86-64 CPUで実行できるとモデルカードに記載。CPUではPyTorch不要。初回起動時にCPU用モデルファイルとデコーダーを取得し、エンジンをビルドまたは取得する。

対応言語: TTS出力は英語、ドイツ語、スペイン語、フランス語、イタリア語、オランダ語、ポルトガル語。英語・ドイツ語が主要言語で、残り5言語はネイティブ話者評価未実施と記載。（出典: https://huggingface.co/TontaubeAI/TontaubeV1.1-Turbo）
日本語対応: TTS出力の対応言語として日本語は列挙されていない。モデルカードは7言語を列挙するが、日本語について明示的な対応・非対応の説明は確認できないため、日本語対応は不明。（出典: https://huggingface.co/TontaubeAI/TontaubeV1.1-Turbo）

## 使い方

- GPUまたはCPU用に `pip install tontaube` を実行し、GPUは `tontaube serve --model turbo`、CPUは `tontaube serve --model turbo --device cpu` で起動する。起動後は `/stream` にリクエストする。ローカルのモデル配置を使う場合は `STREAM_MODEL_PATH` を設定する。

## 変更履歴

- 2026-12-28: 初回登録
