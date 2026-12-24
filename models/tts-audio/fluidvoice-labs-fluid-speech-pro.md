---
name: "Fluid Speech Pro"
genre: "tts-audio"
url: "https://huggingface.co/FluidVoice-Labs/fluid-speech-pro"
model: "FluidVoice-Labs/fluid-speech-pro"
license: "cc-by-4.0"
downloads: 1619
likes: 145
created: "2026-10-30"
updated: "2026-11-13"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2123040022672576928"]
fetched_at: "2026-12-24T05:26:28Z"
---

# Fluid Speech Pro

## 出来ること

- 音声をテキスト化する自動音声認識モデル。カードには25言語の自動判定、句読点・大文字化、NeMoでの単語・区間タイムスタンプ、NeMo・ONNX・MLXでの任意のClean modeが記載されています。Clean modeは反復語やフィラーを除いた編集テキストを出力するため、逐語記録が必要な用途には向かないと説明されています。

## 目的・背景

- FluidVoiceによる0.63BパラメータのFastConformer-TDT音声認識モデルで、NVIDIA Parakeet TDT 0.6B v3を基にしたとモデルカードに記載されています。

## 収録ファイル

- このリポジトリはNeMoおよびTransformers版のモデルです。カードでは別形式としてONNX、MLX、GGUF、Core ML版も案内されています。

## 実行条件

- 入力は16 kHz・モノラル音声。Linux、macOS、Windowsに対応するとカードに記載されています。NVIDIA GPUが高速実行向けで、CPUとApple Siliconでも実行可能との説明です。Transformers版は5.22以降が必要。NeMo版の例ではnemo_toolkit[asr]を使い、CUDAデバイスを指定しています。

対応言語: モデルカードは25言語をサポートすると記載。掲載されたFLEURSの一覧は英語以外の24言語で、エストニア語、ラトビア語、イタリア語、リトアニア語、マルタ語、ハンガリー語、スロバキア語、フィンランド語、チェコ語、ポルトガル語、スロベニア語、ウクライナ語、ギリシャ語、ルーマニア語、スペイン語、スウェーデン語、ポーランド語、ドイツ語、デンマーク語、ブルガリア語、クロアチア語、オランダ語、ロシア語、フランス語。（出典: https://huggingface.co/FluidVoice-Labs/fluid-speech-pro）
日本語対応: モデルカードで確認できる対応言語リスト・評価表に日本語の記載はなく、日本語対応を示す明示的な記述も確認できないため、日本語対応は不明。（出典: https://huggingface.co/FluidVoice-Labs/fluid-speech-pro）

## 使い方

- Transformersでは `pip install -U transformers` の後、`pipeline("automatic-speech-recognition", model="FluidVoice-Labs/fluid-speech-pro")` を作成して音声ファイルを渡します。NeMo版は `pip install "nemo_toolkit[asr]"`、リポジトリから `fluid_speech.py` を取得し、`fluid_speech.load("FluidVoice-Labs/fluid-speech-pro", map_location="cuda")` でロードして `transcribe(["audio.wav"])` を呼び出す手順が示されています。これらはモデル作成者のカードに記載された手順で、ここでは独立した実行検証をしていません。

## 変更履歴

- 2026-12-24: 初回登録
