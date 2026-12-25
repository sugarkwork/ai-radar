---
name: "Irodori-TTS decoderの蒸留手順と評価"
genre: "tts-audio"
url: "https://engineering.dena.com/blog/2026/12/irodori-decoder-distill/"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/gyakuse/status/2133207107877138551"]
fetched_at: "2026-12-25T21:25:45.901950+00:00"
---

# Irodori-TTS decoderの蒸留手順と評価

## テーマ

- Irodori-TTSの音声decoderを小型化し、生成音声だけを使って蒸留する方法と、品質・速度の評価を紹介するDeNAの技術記事。

## 著者の主張

- 著者は、教師decoderからチャネル数を減らした生徒モデルを作り、合成音声由来の潜在表現と教師出力を使って学習したと説明している。記事では、チャネル数768/384、出力24/48 kHzの構成、損失関数、窓の取り方、学習率と15万ステップの設定、RTX 6000 Adaでの評価条件を記載。固定テスト266発話の評価では、チャネル数768・24 kHzのUTMOSが教師と同程度だったこと、decoder単体で最大11.4倍速かったことなどを報告している。これらは記事の著者による報告値。

## 裏取り・注意点

- 記事には再現可能な学習・評価条件が具体的に記載されているため、手順のナレッジ記事として採用。記載された手順・数値は記事を出典とする情報で、独立した実機検証はしていない（unverified）。別環境での実用性・再現性も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- DeNA Engineering「Irodori-TTSのdecoderを蒸留し、最大11倍高速化したモデルを公開します！」

## 変更履歴

- 2026-12-25: 初回登録
