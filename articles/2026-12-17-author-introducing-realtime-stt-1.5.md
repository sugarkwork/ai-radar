---
name: "Introducing Realtime STT-1.5"
genre: "tts-audio"
url: "https://inworld.ai/blog/introducing-realtime-stt-1-5"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:05:10.217406+00:00"
---

# Introducing Realtime STT-1.5

## テーマ

- 音声エージェント向けの音声認識モデル Realtime STT-1.5 の導入手順。既存の Inworld STT 利用者は modelId を inworld/inworld-stt-1.5 に変更する方法が紹介されている。

## 著者の主張

- Inworld STT チームは、SAVA による発話終了検出、話者分離、単語単位の時刻付与を説明している。言語ヒントは language、単語時刻は includeWordTimestamps、話者分離は enableSpeakerDiarization で指定する。対話英語の誤り率が旧モデル比で34%低下したという結果は同社の内部評価による。記事掲載時の説明では音声1時間あたり0.10米ドルで、話者分離と Voice Profile は別料金。

## 裏取り・注意点

- 公式リリースノートでモデルIDと既存エンドポイントの継続利用を確認。公式文書には API キーを用いた REST リクエスト例がある。精度の比較は Inworld 社内の測定で、独立した再現性や実環境での効果は未確認。実用・再現性は未検証（unverified）。非同期文字起こしには支払い方法の登録が必要と課金文書に記載されている。

対応言語: STT-1.5 と STT-1 の音声認識は30言語。Arabic, Cantonese, Chinese, Czech, Danish, Dutch, English, Filipino, Finnish, French, German, Greek, Hindi, Hungarian, Indonesian, Italian, Japanese, Korean, Macedonian, Malay, Persian, Polish, Portuguese, Romanian, Russian, Spanish, Swedish, Thai, Turkish, Vietnamese。（出典: https://docs.inworld.ai/stt/languages）
日本語対応: STT-1.5 と STT-1 の音声認識で日本語に対応。language に ja または ja-JP を指定可能。（出典: https://docs.inworld.ai/stt/languages）

## 出典

- Inworld 発表記事 https://inworld.ai/blog/introducing-realtime-stt-1-5
STT リリースノート https://docs.inworld.ai/release-notes/stt
STT 概要 https://docs.inworld.ai/stt/overview
対応言語 https://docs.inworld.ai/stt/languages
課金条件 https://docs.inworld.ai/portal/billing

## 変更履歴

- 2026-12-22: 初回登録
