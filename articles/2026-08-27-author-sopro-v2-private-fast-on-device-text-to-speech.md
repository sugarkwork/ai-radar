---
name: "Sopro V2: private, fast, on-device text-to-speech"
genre: "tts-audio"
url: "https://research.haloneuro.ai/posts/sopro-v2"
published: "2026-08-27"
flags: ["unverified"]
risk_notes: "公式リポジトリのREADMEを確認したところ、取得できた本文はSopro v1.5の説明で、記事のV2仕様（多言語対応など）と一致しない。記事とREADMEの対象版が異なるため、README由来の仕様としてV2へ流用していない。記事内の性能・品質値も著者報告であり、独立実測ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mswnlz/status/2122435133374451938"]
fetched_at: "2026-12-22T07:41:05.796059+00:00"
---

# Sopro V2: private, fast, on-device text-to-speech

## テーマ

- Samuel VitorinoによるSopro V2 Turboの紹介記事。120Mパラメータの音声クローニング対応テキスト音声合成モデルについて、設計、評価、使い方を説明している。

## 著者の主張

- 著者は、英語・ドイツ語・フランス語・欧州ポルトガル語を対象とし、Apple M3 CPUでオフライン生成0.24 RTF、ストリーミング初回音声約300 ms・0.21 RTF、H100で0.07 RTFと報告している。Seed-TTS-eval test-enではTurboのWER 1.63、LibriSpeech-PC test-cleanのF5-TTS protocolではWER 1.79と記載。比較値は各論文等から引用したものと著者が説明している。著者の評価条件では、Whisper large-v3でWERを算出し、LibriSpeechは1,127サンプルを使用。ローカルデモは `uvx --from sopro soprotts serve` で起動すると案内している。

## 裏取り・注意点

- 記事本文で確認できるのは、著者による手順と自己報告の機能・評価値であり、ここでは実機動作や性能を独立検証していない。記事はブラウザ内で動くONNXデモにも言及し、モバイルでは量子化による品質差や低メモリ端末でのクラッシュ可能性を著者が注意している。公式READMEとして開いたページの本文はv1.5の説明で、V2記事と版が一致しない。

対応言語: 記事では英語、ドイツ語、フランス語、欧州ポルトガル語を対応言語として記載。記事のモデル説明・評価対象としての記載で、独立確認ではない。（出典: https://research.haloneuro.ai/posts/sopro-v2）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Samuel Vitorino, “Sopro V2: private, fast, on-device text-to-speech” (2026-08-27)。記事: https://research.haloneuro.ai/posts/sopro-v2 。公式リポジトリREADME: https://github.com/samuel-vitorino/sopro/blob/main/README.md 。

## 変更履歴

- 2026-12-22: 初回登録
