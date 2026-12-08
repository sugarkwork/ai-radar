---
name: "Introducing Audio Effects in ElevenCreative"
genre: "article"
url: "https://elevenlabs.io/blog/introducing-audio-effects"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "機能と利点の説明はElevenLabsの公式記事によるもので、独立した実機検証ではない。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/tunakan_lab/status/2130135163552018689"]
fetched_at: "2026-12-08T06:39:02.229619+00:00"
---

# Introducing Audio Effects in ElevenCreative

## テーマ

- ElevenCreativeのAudio Effectsで、音声にフィルター、背景ノイズ、空間の残響、話者とマイクの距離、APIでの左右定位を加える方法を紹介する公式記事。

## 著者の主張

- 著者は、Audio Effectsを使うことで、音声生成時に環境音や録音空間の効果を加えられ、別の音声編集ソフトでの後処理を省けると説明している。記事では、ゲーム、映像、広告、ポッドキャスト、訓練、会話エージェントなどの用途例も挙げている。これらは著者による機能・利点の説明。

## 裏取り・注意点

- 記事に記載された手順: Text to Speechではテキストと音声を選び、設定サイドバーで効果を設定して生成する。Agentsでは音声設定にAudio Effectsを追加し、Flowsでは任意の音声ノードに追加する。APIではリクエストにaudio_effectsパラメータを渡す。公式API資料ではText to Speech APIのaudio_effectsを確認でき、効果のIDが不明な場合のエラーや、ステレオ出力に関する形式制限も記載されている。公式製品ガイドはWeb UIでの効果適用先をText to Speechタブとし、対話にはText to Dialogue APIを案内している。Flows、Agentsを含む対応範囲の詳細は記事の説明に基づく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式記事: https://elevenlabs.io/blog/introducing-audio-effects
公式Text to Speech APIリファレンス: https://elevenlabs.io/docs/api-reference/text-to-speech/convert
公式Text to Speech製品ガイド: https://elevenlabs.io/docs/eleven-creative/playground/text-to-speech

## 変更履歴

- 2026-12-08: 初回登録
