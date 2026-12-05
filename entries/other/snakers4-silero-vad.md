---
name: "Silero VAD"
genre: "other"
url: "https://github.com/snakers4/silero-vad"
repo: "snakers4/silero-vad"
stars: 10739
forks: 897
open_issues: 18
size_kb: 125304
language: "Python"
created: "2020-11-23"
updated: "2026-11-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 20
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/naldzyul/status/2124588462317732248"]
fetched_at: "2026-11-23T04:13:04.062204+00:00"
---

# Silero VAD

> 出典の確認日時: 2026-11-23 04:12 UTC ～ 2026-11-23 04:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 事前学習済みのVoice Activity Detector（VAD）で、音声から発話区間を検出する。READMEではIoT・エッジ・モバイル、データのクリーニング、電話・コールセンター自動化、音声インターフェースなどの用途を挙げている。精度や速度に関する数値はREADMEからの説明で、ここでは独立に検証していない。

## 目的・背景

- 発話検出を音声処理や音声インターフェースの前処理などに利用するためのモデルとライブラリ。READMEは8000 Hzと16000 Hzのサンプリングレートに対応すると説明している。

## 依存関係

- Python例はPython 3.8以上、RAM 1 GB以上、AVX・AVX2・AVX-512・AMXのいずれかを備えたx86-64 CPUをシステム要件として記載。必須依存はtorch>=1.12.0。音声入出力にはsilero-vad[audio]またはsilero-vad[codec]、ONNX利用にはsilero-vad[onnx-cpu]またはsilero-vad[onnx-gpu]の追加依存が必要。torchcodecを使う場合はシステムにFFmpeg（4〜9）が必要とREADMEにある。

## 実行条件

- モデル本体はtorchのみで利用でき、音声を別途読み込んで1次元float32のtorch.Tensorをget_speech_timestampsに渡せる。READMEはONNX Runtimeのみを使う場合、対応する他のシステムアーキテクチャでも実行可能と説明する一方、入出力の実装とラッパー・例・後処理の適用が必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：`pip install silero-vad[audio]`。Pythonで`from silero_vad import load_silero_vad, read_audio, get_speech_timestamps`を読み込み、`model = load_silero_vad()`、`wav = read_audio('path_to_audio_file')`の後、`get_speech_timestamps(wav, model, return_seconds=True)`で秒単位の発話タイムスタンプを取得する。

## 変更履歴

- 2026-12-05: 初回登録
