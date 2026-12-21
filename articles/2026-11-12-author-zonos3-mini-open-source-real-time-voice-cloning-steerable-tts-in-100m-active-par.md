---
name: "ZONOS3-Mini: Open-Source Real-Time Voice Cloning & Steerable TTS in 100M Active Parameters"
genre: "tts-audio"
url: "https://huggingface.co/blog/Zyphra/zonos3-mini"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "記事に記載されたレイテンシや品質評価は著者側の報告であり、独立した実機検証は確認していません。実用時の性能はハードウェアや実行環境に依存します。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/marcelopivovar/status/2121013277333586430"]
fetched_at: "2026-12-21T01:58:54.571800+00:00"
---

# ZONOS3-Mini: Open-Source Real-Time Voice Cloning & Steerable TTS in 100M Active Parameters

## テーマ

- ZONOS3-Miniの多言語音声合成、ゼロショット音声クローニング、音声制御機能と、記事に記載された推論・サービング手順。

## 著者の主張

- 記事の著者は、モデルが43言語に対応し、100Mのアクティブパラメータを持つと説明しています。また、M3 MacBook Airで初回音声まで150ms未満などの性能値を報告しています。これらの性能値は著者の記述であり、独立測定としては扱いません。

## 裏取り・注意点

- 記事にはSGLang-Omniでサーバーを起動し、OpenAI互換の音声合成エンドポイントへリクエストする例があります。記事ではモデル重みをApache 2.0、ランタイムと参照コードをMITと説明しています。性能・品質の実用上の再現性は未確認です。

対応言語: 記事は43言語を列挙: English, French, Spanish, German, Italian, Portuguese, Dutch, Greek, Swedish, Danish, Norwegian, Finnish, Polish, Czech, Slovak, Hungarian, Romanian, Bulgarian, Russian, Ukrainian, Turkish, Arabic, Hebrew, Georgian, Mandarin Chinese, Japanese, Korean, Vietnamese, Indonesian, Malay, Thai, Tagalog, Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Urdu。記事上の主張であり、独立検証ではない。（出典: https://huggingface.co/blog/Zyphra/zonos3-mini）
日本語対応: 記事の対応言語一覧に日本語を含む（音声合成の対応言語として著者が記載）。（出典: https://huggingface.co/blog/Zyphra/zonos3-mini）

## 出典

- 著者・ZyphraによるHugging Face記事。記事内に公開日、対応言語一覧、利用手順、ライセンスの説明があります。

## 変更履歴

- 2026-12-21: 初回登録
