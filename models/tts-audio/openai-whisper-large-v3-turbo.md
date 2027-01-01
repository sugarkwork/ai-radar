---
name: "Whisper large-v3-turbo"
genre: "tts-audio"
url: "https://huggingface.co/openai/whisper-large-v3-turbo"
model: "openai/whisper-large-v3-turbo"
license: "mit"
downloads: 4652882
likes: 3618
created: "2024-10-01"
updated: "2024-10-04"
flags: ["unverified"]
risk_notes: "モデルカードは誤った発話の生成（hallucination）の可能性を挙げ、実運用前に対象の状況・分野で評価するよう推奨している。リアルタイム文字起こしはそのままでは提供されない。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/masahirochaen/status/2137792152315068599"]
fetched_at: "2027-01-01T14:53:21+00:00"
---

# Whisper large-v3-turbo

## 出来ること

- 音声の文字起こし、音声から英語への翻訳、文または単語単位のタイムスタンプ出力に利用できる。公式モデルカードにはTransformersのpipelineを使った実行例がある。

## 目的・背景

- Whisper large-v3を枝刈りした上で微調整したモデル。モデルカードによるとデコーダ層を32層から4層に減らし、速度向上と引き換えに品質がわずかに低下すると説明されている。

## 収録ファイル

- Hugging Face上でモデル重みと設定・トークナイザー等の関連ファイルを配布。

## 実行条件

- Transformers対応。公式例ではPython、PyTorch、Transformersを使用し、音声データセット例ではdatasets[audio]とaccelerateもインストールする。CUDAが利用可能ならGPUとfloat16、そうでなければCPUとfloat32を選ぶ例が記載されている。必要な実機性能やメモリ量はモデルカードの例からは確定できない。

対応言語: 多言語モデル。公式モデルカードは多言語の音声認識および音声翻訳を説明し、Hub表示では99言語とされる。（出典: https://huggingface.co/openai/whisper-large-v3-turbo）
日本語対応: 日本語を含む多言語音声認識に対応するモデルとして掲載されている。モデルカードの説明は多言語対応を示すが、個別の日本語精度は保証していない。（出典: https://huggingface.co/openai/whisper-large-v3-turbo）

## 使い方

- 公式例では transformers.pipeline("automatic-speech-recognition", model="openai/whisper-large-v3-turbo") でpipelineを作成し、音声ファイルのパスを渡して文字起こしする。翻訳はgenerate_kwargs={"task":"translate"}、タイムスタンプはreturn_timestamps=Trueまたは"word"を指定する例がある。

## 変更履歴

- 2027-01-01: 初回登録
