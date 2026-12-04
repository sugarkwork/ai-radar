---
name: "ComfyUI-IrodoriTTS"
genre: "tts-audio"
url: "https://github.com/hybskgks28275/ComfyUI-IrodoriTTS"
repo: "hybskgks28275/ComfyUI-IrodoriTTS"
license: "MIT"
stars: 4
language: "Python"
created: "2026-10-08"
updated: "2026-11-23"
forks: 1
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 22
size_kb: 285
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとFP8の実生成は未検証です。LargeをVRAM 8 GB環境で使う場合の最低システムRAM容量も未検証です。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/umiyuki_ai/status/2126955897171963939"]
fetched_at: "2026-11-30T10:32:02.017572+00:00"
---

# ComfyUI-IrodoriTTS

## 出来ること

- Irodori-TTS-v4.1-Small、Irodori-TTS-v4-Largeと各公式量子化版を使い、ComfyUIから日本語音声を生成します。テキストのみ、キャプション、参照音声、Speaker Inversionを組み合わせる6モードに対応。複数の参照音声の選択・順序指定、学習済みLoRAの適用、長文の分割生成もできます。出力は48 kHz・モノラルのComfyUI `AUDIO`です。

## 目的・背景

- ComfyUI V3 API形式のカスタムノードとして、Irodori-TTSの生成をワークフローに組み込みます。学習とモデル量子化の処理は含みません。

## 依存関係

- README記載の依存パッケージは`requirements.txt`から導入します。公式量子化モデルには追加で`requirements-quantized.txt`、LoRAには`requirements-lora.txt`が必要です。

## 実行条件

- Python 3.10以上で動作するComfyUIと、V3 APIの`MultiCombo`・`MultiType`に対応するComfyUIが必要です。通常版はCPUでも実行できますが、生成に時間がかかるとREADMEにあります。GPU生成にはCUDA対応PyTorchとNVIDIA GPUが必要です。量子化版はCUDA専用で、方式ごとにGPU要件があります。

対応言語: 音声生成の読み上げ対象は日本語。README記載範囲では、日本語以外の読み上げ対応言語は確認できない。（出典: https://github.com/hybskgks28275/ComfyUI-IrodoriTTS）
日本語対応: 日本語の読み上げ音声生成に対応。READMEの記載はこのノードの生成対象についての説明。（出典: https://github.com/hybskgks28275/ComfyUI-IrodoriTTS）

## 最短手順

- 1. ComfyUIの`custom_nodes/`で`git clone https://github.com/hybskgks28275/ComfyUI-IrodoriTTS.git`を実行します。2. ComfyUIが使用するPython環境で、ノードのディレクトリから`python -m pip install -r requirements.txt`を実行します。量子化版またはLoRAを使う場合は、それぞれ追加のrequirementsファイルもインストールします。3. ComfyUIを再起動し、ワークフローを読み込みます。4. `text`に読み上げ文を入力し、必要なモードの入力を設定して実行します。

## 変更履歴

- 2026-12-04: 初回登録
