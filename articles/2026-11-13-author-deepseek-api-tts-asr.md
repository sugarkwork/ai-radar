---
name: "DeepSeek API：TTS・ASR公式ガイド"
genre: "tts-audio"
url: "https://api-docs.deepseek.com/zh-cn/"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "公式文書の機能説明と手順を掲載。実機での動作や出力品質は独立検証していない。APIキーが必要。TTSはテキスト10,000課金文字まで、ASRは音声120秒・8 MiBまでなどの制約がある。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2132461505497252093"]
fetched_at: "2026-12-26T16:40:46.444521+00:00"
---

# DeepSeek API：TTS・ASR公式ガイド

## テーマ

- DeepSeek APIの音声合成（TTS）と音声認識（ASR）の公式ガイド。TTSはテキストを音声に変換し、ASRは音声ファイルをテキストに転写する。

## 著者の主張

- 投稿者は、DeepSeek公式API文書にTTSとASRが追加されたと紹介し、音声アシスタント開発を一つのDeepSeek APIでまかなえる可能性を述べている。後半は投稿者の見通しであり、公式資料による保証ではない。

## 裏取り・注意点

- 公式ガイドはTTSのHTTP全体合成とWebSocketストリーミング、ASRの一括音声転写手順を掲載。TTSにはAPIキー認証、最大10,000課金文字、対応言語の自動判定が記載される。ASRもAPIキー認証で、16-bit PCM WAVまたはOgg Opus、最大120秒・8 MiB。公式資料には日本語がTTS・ASR双方の対応言語として記載されている。ここで確認したのは公式文書上の仕様で、実機動作・精度・音声品質の独立確認はしていない。

対応言語: TTS：普通話、中国語（広東語）、英語、日本語、韓国語、マレー語、アラビア語、インドネシア語、タイ語、ベトナム語。ASR：中国語、広東語、英語、日本語、韓国語、ドイツ語、フランス語、スペイン語、ポルトガル語、イタリア語、ロシア語、アラビア語、ヒンディー語、インドネシア語、ベトナム語、タイ語、トルコ語、マレー語、フィリピン語、ポーランド語、ハンガリー語。各機能とも言語パラメータはなく、入力から自動判定。（出典: https://api-docs.deepseek.com/zh-cn/guides/tts/）
日本語対応: 日本語はTTSの読み上げ入力言語とASRの音声認識言語の双方に明記されている。言語指定パラメータはなく自動判定。（出典: https://api-docs.deepseek.com/zh-cn/guides/tts/）

## 出典

- [DeepSeek API公式・TTSガイド（中国語）](https://api-docs.deepseek.com/zh-cn/guides/tts/)；[DeepSeek API公式・ASRガイド（中国語）](https://api-docs.deepseek.com/zh-cn/guides/asr/)；[DeepSeek API公式・更新ログ](https://api-docs.deepseek.com/zh-cn/updates/)

## 変更履歴

- 2026-12-26: 初回登録
