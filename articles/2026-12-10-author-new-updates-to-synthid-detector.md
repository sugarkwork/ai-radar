---
name: "New updates to SynthID Detector"
genre: "article"
url: "https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "Verify AIはallowlistによる利用制限がある。Google公式ドキュメントではJPEG・PNG・WebP画像が対象で、検出は確率的であり誤検出・見逃しがあり得ると説明されている。Google Cloudの利用条件、クォータ、アカウント要件の個別適用はここでは確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/N6MAC41717/status/2131163346888212849"]
fetched_at: "2026-12-27T23:18:23.604097+00:00"
---

# New updates to SynthID Detector

## テーマ

- GoogleのSynthID DetectorとVerify AIに関する更新告知。

## 著者の主張

- Googleは、SynthID Detectorがアップロードされた画像・動画・音声について、Googleや提携先のSynthID watermarkと併せてC2PA Content Credentialsを確認できるようになったと説明している。また、Google Cloudが画像向けVerify AI APIを一般提供すると告知している。

## 裏取り・注意点

- Google公式のGemini platform資料には、Verify AIが画像のAI生成可能性をカテゴリ値で返し、C2PA情報も同じ応答で扱うこと、JPEG・PNG・WebPに対応すること、およびAPI利用手順が記載されている。公式資料はallowlistによる利用と、検出の誤検出・見逃しの可能性も明記している。これらはGoogleの資料に基づく確認で、独立した実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google公式告知記事およびGoogle Cloud公式Verify AIドキュメント。

## 変更履歴

- 2026-12-27: 初回登録
