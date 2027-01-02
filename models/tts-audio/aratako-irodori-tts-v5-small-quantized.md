---
name: "Irodori-TTS-v5-Small-Quantized"
genre: "tts-audio"
url: "https://huggingface.co/Aratako/Irodori-TTS-v5-Small-Quantized"
model: "Aratako/Irodori-TTS-v5-Small-Quantized"
license: "mit"
downloads: 0
likes: 5
created: "2026-12-07"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "投稿にある漢字読み正解率・話者識別精度の改善値、48 kHz出力、最大120秒の参照音声、および音声透かしについて、この量子化モデルカードでは根拠を確認できなかった。量子化版の生成実行はCUDAで確認済みとの作者記載があるが、出力品質はベンチマーク評価されていない。CPU、ROCm、Intel XPUは未検証。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2130147666634145827"]
fetched_at: "2027-01-02T04:23:25.728965+00:00"
---

# Irodori-TTS-v5-Small-Quantized

## 出来ること

- 量子化版のモデルカードは、音声クローニング、VoiceとStyleを分けたテキストによる音声設計、タグによる制御、既存音声の続きの生成に対応すると説明している。量子化版はベースモデルと同じ入力・オプションを使う。

## 目的・背景

- ベースモデル Aratako/Irodori-TTS-v5-Small の重みをtorchaoで事後量子化した配布物。FP32ベースチェックポイントは4,528 MiBと記載され、量子化版では互換性のある層を低精度化している。

## 収録ファイル

- INT4 weight-only、INT8 weight-only、INT8 dynamic、FP8 weight-only、FP8 dynamicの各バリアントと共有tokenizerがある。INT4 weight-onlyのチェックポイントは1,213 MiB。

## 実行条件

- 推論時は --model-precision bf16 を指定する。INT4 weight-onlyはNVIDIA Ampere以降（compute capability 8.0以上）向けで、CUDA tinygemm INT4 kernelを使用する。モデルカード記載の導入例はCUDA 12.8環境。CPU、ROCm、Intel XPUは利用可能なPyTorch/torchao kernelに依存し、このリリースでは未検証。

対応言語: 日本語TTSモデル。量子化版はベースモデルと同じ入力・オプションを使う。英語を含む他言語の対応状況は、この量子化モデルカードでは確認できない。（出典: https://huggingface.co/Aratako/Irodori-TTS-v5-Small-Quantized）
日本語対応: 日本語テキストの音声合成に対応するとモデルカードが明記している。（出典: https://huggingface.co/Aratako/Irodori-TTS-v5-Small-Quantized）

## 使い方

- 公式例ではIrodori-TTSリポジトリを取得し、uv sync --extra cu128 で環境を用意する。infer.py に --hf-checkpoint Aratako/Irodori-TTS-v5-Small-Quantized/int4-weight-only と --model-precision bf16 を渡し、--text と --output-wav で入力テキストと出力先を指定する。他の量子化バリアントもチェックポイント末尾のサブフォルダ名を置き換えて選ぶ。

## 変更履歴

- 2027-01-02: 初回登録
