---
name: "Hojo-TTS-Light-V2-ja"
genre: "tts-audio"
url: "https://huggingface.co/ayousanz/Hojo-TTS-Light-V2-ja"
model: "ayousanz/Hojo-TTS-Light-V2-ja"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "unverified。CPUで実時間より速いという投稿の主張について、この日本語モデル固有のCPU機種別実測値は確認できない。実用性・再現性は未確認。"
downloads: 60
likes: 3
created: "2026-12-18"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ayousanz/status/2134114985987219686"]
fetched_at: "2026-12-22T14:51:26Z"
---

# Hojo-TTS-Light-V2-ja

## 出来ること

- 配布者によると、参照音声を使って話者の声に近い読み上げ音声を生成するゼロショットTTS。CUDAとCPU（ONNX）の推論経路を案内している。本人の明示的かつ適法な同意を得た声のみ使用する。

## 目的・背景

- HojoAI/Hojo-TTS-Light-V2の公開重みを日本語向けに継続学習したコミュニティ版。配布者は仮名43字を追加し、H100 1枚で約8.6時間学習したと報告している。HojoAI公式版とは区別する。

## 収録ファイル

- モデルカード、モデル重み、Apache 2.0ライセンス、学習データの帰属表示NOTICE.mdを配布。学習・評価コードは別のGitHubリポジトリのdev/japanese-adaptationブランチに案内されている。

## 実行条件

- 配布者の手順ではGit、uv、Hugging Face CLI、Python環境と参照音声を用意する。日本語入力はMecariで読み・アクセント表記へ変換する。CUDA用hojo_torchとCPU用hojo_onnxが案内されている。OS固有の対応条件は不明。

対応言語: 音声合成は日本語・英語・中国語と配布者が記載。日本語はMecariによる読み・アクセント表記への変換が必要。（出典: https://huggingface.co/ayousanz/Hojo-TTS-Light-V2-ja）
日本語対応: 日本語音声合成に対応。入力文をMecariで読み・アクセント付き表記に変換して渡す。（出典: https://huggingface.co/ayousanz/Hojo-TTS-Light-V2-ja）

## 使い方

- 配布者の手順は、指定ブランチを取得し、`uv sync --extra jp --extra eval` で依存関係を準備し、`hf download ayousanz/Hojo-TTS-Light-V2-ja --local-dir ../Hojo-TTS-Light-V2-ja` で重みを配置する。`hojo_jp.text.to_synth_text` で入力を変換し、`hojo_torch.create` にモデルディレクトリと許諾済み参照音声を渡す。CPUでは `hojo_onnx` を使用する。`chunk_max_chars="auto"` が推奨され、参照音声は合成文と同じ言語の話者を選ぶ。

## 変更履歴

- 2026-12-22: 初回登録
