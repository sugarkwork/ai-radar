---
name: "Vercel AI GatewayでSeedance 2.6を利用する"
genre: "video-gen"
url: "https://vercel.com/changelog/seedance-2-6-now-available-on-ai-gateway"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "動画生成の品質改善や出力仕様はVercel記事の説明であり、独立した実測結果ではない。掲載コードの実行結果と再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/x_autonomy/status/2134356349618110848"]
fetched_at: "2026-12-21T18:15:00.591529+00:00"
---

# Vercel AI GatewayでSeedance 2.6を利用する

## テーマ

- Vercel AI Gateway経由でByteDanceのSeedance 2.6を使い、テキストや参照素材から動画を生成する方法。

## 著者の主張

- Vercelの記事は、モデル名を`bytedance/seedance-2.6`としてAI SDKの`experimental_generateVideo`を呼ぶ例を示す。例では`prompt`、`aspectRatio`、`duration`を指定し、参照画像や動画を使う場合は`inputReferences`に`data`と`mediaType`を渡す。Vercelは、テキスト、最初と最後のフレーム、最大50件の参照素材による生成や、既存クリップの編集・延長に対応すると説明している。また、出力は4〜30秒、24fps、720p・1080p・4Kなどと記載している。これらは記事の説明であり、独立実測ではない。

## 裏取り・注意点

- 公式記事に具体的なコード例と設定項目があるため、その内容を手順として掲載した。コードの実行や出力品質、再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式記事「Seedance 2.6 now available on AI Gateway」https://vercel.com/changelog/seedance-2-6-now-available-on-ai-gateway

## 変更履歴

- 2026-12-22: 初回登録
