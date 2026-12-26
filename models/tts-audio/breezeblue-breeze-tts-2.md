---
name: "Breeze TTS 2"
genre: "tts-audio"
url: "https://huggingface.co/BreezeBlue/Breeze-TTS-2"
model: "BreezeBlue/Breeze-TTS-2"
license: "other"
downloads: 18643
likes: 1041
created: "2026-08-25"
updated: "2026-09-09"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2123976197788914052"]
fetched_at: "2026-12-26T08:52:27+00:00"
---

# Breeze TTS 2

## 出来ること

- 英語・中国語の音声合成に対応するとモデルカードに記載。参照音声と正確な文字起こしを使うvoice clone、自然言語の指示から声を設計するvoice design、参照話者の声を保ちながら話し方を指示するvoice direction、テキスト内の記法による発声イベント、ストリーミング生成を案内している。速度・品質に関する数値は配布者の記載であり、独立実測ではない。

## 目的・背景

- リアルタイム対話向けとして配布されているオープンウェイトのTTSモデル。モデルカードは、ウォームアップ後のNVIDIA H100でのTTFAやRTFなどの性能値を記載している。

## 収録ファイル

- Safetensors形式のモデルチェックポイントを配布。モデルカードによるとモデル規模は3Bパラメータで、F32およびBF16のテンソル型が示されている。推論コードは別の公式GitHubリポジトリに案内されている。

## 実行条件

- モデルカード記載の条件はLinux、Python 3.10以降、CUDA対応NVIDIA GPU、Breeze TTS 2チェックポイント。eager推論で約7.7 GiB、--fast-all利用時は約14.4 GiBのGPUメモリが必要とされ、推奨GPUメモリはそれぞれ12 GB、24 GB。依存パッケージは推論コード側のrequirements.txtから導入する案内。

対応言語: モデルカードが音声生成の対応言語として明記しているのは英語と中国語。voice cloneとvoice designの例も両言語で掲載。日本語対応は記載から確認できない。（出典: https://huggingface.co/BreezeBlue/Breeze-TTS-2）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick Startでは、公式推論コードを取得し、requirements.txtの依存関係を導入してからCLIのinfer.pyにチェックポイント、入力テキスト、必要に応じて参照音声・文字起こし・指示文を渡す手順を掲載。voice designでは指示文の言語を対象テキストに合わせ、指示追従を強める例として--cfg-scale 4を示している。

## 変更履歴

- 2026-12-26: 初回登録
