---
name: "Whisper Large V3 Turbo (MLX)"
genre: "tts-audio"
url: "https://huggingface.co/mlx-community/whisper-large-v3-turbo"
license: "対象配布カードでは不明。元モデルはMIT"
flags: ["unverified"]
risk_notes: "対象配布カードにはライセンスの明記を確認できない。OpenAIの元モデルはMIT表記。投稿のリアルタイム性能に関する優位性は比較条件や測定結果が不明。実用・再現性は未確認。"
model: "mlx-community/whisper-large-v3-turbo"
downloads: 457422
likes: 130
created: "2024-10-01"
updated: "2026-04-12"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2135234994155204988"]
fetched_at: "2026-12-22T14:00:38.537986+00:00"
---

# Whisper Large V3 Turbo (MLX)

## 出来ること

- 音声ファイルをテキストに書き起こす。OpenAI Whisper large-v3-turboをMLX形式に変換した配布物。

## 目的・背景

- Apple Silicon上でのローカル音声認識に利用するためのモデル。元モデルはデコーダーの層数を32から4へ削減した構成と説明されている。投稿者は語学学習システムのASRに利用すると紹介している。

## 収録ファイル

- 配布ツリーにREADME.md、config.json、weights.safetensors、.gitattributesを確認。表示サイズは約1.61 GB。

## 実行条件

- MLX WhisperはApple Silicon向け。配布カードはmlx-whisperのインストールを案内している。初回利用時にはモデル取得が必要。

対応言語: 元のWhisper多言語モデルの音声入力・書き起こしに英語、中国語、ドイツ語、スペイン語、日本語など。MLX変換版の言語別精度は未確認。（出典: https://github.com/openai/whisper/blob/main/whisper/tokenizer.py）
日本語対応: 元のWhisperの言語定義に日本語を収録。対象MLX版の日本語精度は未確認。（出典: https://github.com/openai/whisper/blob/main/whisper/tokenizer.py）

## 使い方

- `pip install mlx-whisper` で導入し、`import mlx_whisper` の後に `result = mlx_whisper.transcribe("audio.wav", path_or_hf_repo="mlx-community/whisper-large-v3-turbo")` を呼び出す。配布カードのモデルIDはPython文字列として引用符を付けて記載した。

## 変更履歴

- 2026-12-22: 初回登録
