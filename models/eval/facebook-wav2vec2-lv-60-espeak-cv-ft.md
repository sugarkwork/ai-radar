---
name: "Wav2Vec2-Large-LV60 espeak CV FT"
genre: "eval"
url: "https://huggingface.co/facebook/wav2vec2-lv-60-espeak-cv-ft"
model: "facebook/wav2vec2-lv-60-espeak-cv-ft"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿は音素・イントネーション評価用途として紹介しているが、公式カードで確認できるのは音素ラベルの認識。イントネーション採点機能やリアルタイム性能の根拠は確認できない。日本語入力への対応条件は不明。"
downloads: 745151
likes: 77
created: "2022-03-02"
updated: "2023-10-31"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2135234994155204988"]
fetched_at: "2026-12-22T14:01:42Z"
---

# Wav2Vec2-Large-LV60 espeak CV FT

## 出来ること

- 16 kHzの音声から音素ラベル列を認識する。発音評価システムの音素転写部分に利用できる。

## 目的・背景

- 多言語Common Voiceで微調整したwav2vec 2.0モデル。音素認識と未学習言語への転移を扱う研究に基づく。

## 収録ファイル

- モデル重み、設定、音素語彙、プロセッサー設定などが公開されている。

## 実行条件

- 音声入力は16 kHz。公式例はPyTorchとTransformersを使用。単語への変換には音素ラベルと単語を対応付ける辞書が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Wav2Vec2ProcessorとWav2Vec2ForCTCで対象モデルを読み込み、音声配列を前処理して推論し、出力をデコードする。公式READMEにコード例がある。

## 変更履歴

- 2026-12-22: 初回登録
