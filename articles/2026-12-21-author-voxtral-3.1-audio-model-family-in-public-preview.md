---
name: "Voxtral 3.1 audio model family in Public Preview"
genre: "tts-audio"
url: "https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "3.1各モデルの日本語対応範囲、無料枠、カード要否、アカウント別の利用上限は確認できない。料金は地域別推論などで変わる場合がある。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/OLDPANN/status/2136328347890389165"]
fetched_at: "2026-12-25T06:35:54.903481+00:00"
---

# Voxtral 3.1 audio model family in Public Preview

## テーマ

- Mistralが公開プレビューとして提供するVoxtral 3.1の文字起こし3モデルと音声合成1モデル。Mistral APIおよびAI Studioで利用する際の機能と料金を紹介する。

## 著者の主張

- Mistralによると、Mini TranscribeとSmall Transcribeは54言語のファイル文字起こしと話者分離に対応する。標準料金はそれぞれ音声1分当たり$0.0035、$0.004で、60分換算では$0.21、$0.24。Realtime版は46言語・方言、500ミリ秒未満の遅延、発話終了検出、オンデマンドのflushを掲げ、$0.008/分。Mini TTSは39言語、50超の方言、43のプリセット音声、即時・専門的な音声クローンを提供し、$13/100万文字。

## 裏取り・注意点

- 公式リリースノートは、文字起こしの候補言語を2〜5個指定する方法、広東語コードyue、Mini・Smallのspeaker_references、APIで最大2 GB、AI Studioで最大1 GBの音声入力を記載している。TTSには[pause]、[pause=long]、表現度1.0〜4.0、音声クローン用参照クリップ30秒上限が記載されている。表現度など一部の設定はリアルタイムセッション向け。公式料金表でも各単価を確認した。投稿の「离线」は録音済み音声の一括文字起こしを指す文脈で、対象リリースはMistralホストの公開プレビュー。ローカル実行可能な重みの配布はこの資料では確認できない。精度や遅延は提供者の説明であり、独立実測値として扱わない。言語仕様ページの文字起こし一覧は3.0を明記しているため、3.1への一括適用は避けた。

対応言語: 3.1公式発表ではMini・Smallファイル文字起こし54言語、Realtime文字起こし46言語・方言、Mini TTS 39言語・50超の方言。文字起こしに広東語yueを明記。（出典: https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mistral公式リリースノート https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family ／ 公開日一覧 https://docs.mistral.ai/resources/release-notes ／ API料金表 https://docs.mistral.ai/inference/pricing?currency=usd ／ 音声言語仕様 https://docs.mistral.ai/studio/audio/specs-and-limits/languages

## 変更履歴

- 2026-12-25: 初回登録
