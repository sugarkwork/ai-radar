---
name: "On-Device Speech Recognition and Text-to-Speech in Google AI Edge Gallery"
genre: "article"
url: "https://developers.googleblog.com/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/"
published: "2026-11-10"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GlobalFeedAI/status/2121636608138944938"]
fetched_at: "2026-12-21T09:28:48.196121+00:00"
---

# On-Device Speech Recognition and Text-to-Speech in Google AI Edge Gallery

## テーマ

- Google AI Edge Galleryで音声認識と音声合成を端末内の小規模言語モデルに組み合わせる方法。最新アプリでXR Language TeacherまたはAI Chatを開く。Model ManagementでASR・TTS、音声、言語パックを選び、AI ChatのAuto-play TTSを有効にすると読み上げを試せる。開発時はAndroid向けにML Kit、複数プラットフォーム向けにMediaPipe TasksとLiteRTを検討する。

## 著者の主張

- Google AI Edge TeamとAndroid ML Teamは、AndroidのML Kitで100以上の言語の音声認識を実時間の10倍の速度で処理し、TTSは約100msで音声生成を開始すると説明する。OS統合モデルによるAPK増分は0MBとしている。MediaPipeではParakeet-TDT-0.6B-v3を音声認識、PocketTTS・Kokoro・Phononを音声合成の例として紹介する。

## 裏取り・注意点

- 公開日、構成、操作方法、性能値の記述を公式記事で確認した。性能値は著者の報告であり、独立実測ではない。端末やモデルによる性能差があり得る。モデルや言語パックの取得には事前のダウンロードが必要な場合がある。実機での動作・実用性・再現性は未確認。

対応言語: 記事によればML Kit ASRは100以上の言語、TTSは21ロケール。PocketTTSとKokoroは多言語TTS、Phononは英語TTS。個別言語一覧は記事では不明。（出典: https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Developers Blog、2026年11月10日、Google AI Edge Team / Android ML Team。https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/

## 変更履歴

- 2026-12-22: 初回登録
