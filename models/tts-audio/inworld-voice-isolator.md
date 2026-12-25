---
name: "Inworld Voice Isolator v1"
genre: "tts-audio"
url: "https://huggingface.co/inworld/voice-isolator"
model: "inworld/voice-isolator"
license: "apache-2.0"
downloads: 108162
likes: 923
created: "2026-11-14"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "v1のオフラインモデルはv1.5に置き換えられており、現行の既定オフラインモデルではない。投稿の64Mパラメータ、8秒窓、2出力の説明はv1の記述として扱う。配布元の説明に基づく内容で、独立した実機検証はしていない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123718001878806633"]
fetched_at: "2026-12-25T18:28:52Z"
---

# Inworld Voice Isolator v1

## 出来ること

- 録音音声やライブ音声から話者の声を分離する音声ノイズ抑制モデル。v1のオフライン版は主話者を残し、背景音を別出力する。公式カードのv1説明では、2つの48 kHz float32 WAVは入力に整列し、合計するとモノラル入力に戻る。リアルタイム版はモノラル音声をストリーミング処理し、声を出力する。

## 目的・背景

- 背景音を抑えた結果、文末や息・笑い声など話者由来の音まで失われていないか、背景側の出力を聴いて確認する用途が投稿で紹介されている。公式カードは話者自身の非言語音を学習例に含めたと説明している。

## 収録ファイル

- モデルカードにはコードと重みがApache-2.0と記載されている。独立した実行・出力確認はしていない。

## 実行条件

- 公式カード記載の最低条件はPython 3.10以上、PyTorch 2.1以上。CUDA、Apple silicon（PyTorch 2.6以上のMPS）、CPUを選択できる。v1のリアルタイム版は48 kHzモノラル入力に対応し、20 ms先読み時のアルゴリズム遅延は63 ms（デバイス処理時間を除く）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのQuick startは `pip install inworld-voice-isolation` の後、`voice-isolate input.wav output.wav` を実行する例を示す。v1のオフライン版は重複する窓で長尺音声を処理する。現行カードには会話全員を残す設定やストリーミングCLIの例もあるが、既定のオフラインチェックポイントはv1.5なので、v1の説明と混同しないこと。

## 変更履歴

- 2026-12-25: 初回登録
