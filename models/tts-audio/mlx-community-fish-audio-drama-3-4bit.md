---
name: "Fish Audio Drama 3 MLX 4-bit"
genre: "tts-audio"
url: "https://huggingface.co/mlx-community/fish-audio-drama-3-4bit"
license: "other"
flags: ["unverified"]
risk_notes: "投稿のリアルタイム性能が他の全アプリを上回るという主張は比較根拠を確認できない。モデルカードの速度・メモリ値は配布者報告。商用利用・ホストサービスにはライセンス条件がある。"
model: "mlx-community/fish-audio-drama-3-4bit"
downloads: 3554
likes: 19
created: "2026-10-14"
updated: "2026-10-31"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2135234994155204988"]
fetched_at: "2026-12-22T14:03:41Z"
---

# Fish Audio Drama 3 MLX 4-bit

## 出来ること

- 配布者によれば、参照音声を使った音声合成、複数話者、ストリーミング生成に対応する。

## 目的・背景

- Fish Audio Drama 3 を Apple Silicon 向けの MLX 形式に変換した非公式版。投稿ではローカル語学学習の TTS として紹介されている。Fish Audio の公式配布・承認はない。

## 収録ファイル

- 重みの safetensors 6分割、codec.safetensors、config.json、トークナイザー関連ファイル、chat_template.jinja、README、LICENSE、NOTICE。

## 実行条件

- Apple Silicon、mlx-audio 0.6.2 以降。配布者は生成時ピーク約26 GBと報告。M3 Max での速度報告は音声キャッシュ済み等の条件付き。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- `pip install -U "mlx-audio>=0.6.2"` で準備し、`python -m mlx_audio.tts.generate --model mlx-community/fish-audio-drama-3-4bit --text "Hello." --ref_audio reference.wav --ref_text "Reference transcript."` で生成する。Python API では `model.generate()` に `stream=True` を指定する例がある。

## 変更履歴

- 2026-12-22: 初回登録
