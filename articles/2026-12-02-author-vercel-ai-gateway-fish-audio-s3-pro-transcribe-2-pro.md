---
name: "Vercel AI GatewayでFish Audio S3 Pro／Transcribe 2 Proを試す"
genre: "article"
url: "https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "無料提供は告知上2026年12月31日まで。Playgroundの操作にはVercelへのサインインが必要か、アカウント/APIキー/カードが必要か、無料枠の上限・適用条件は告知に記載がなく不明。公式モデルページは利用がチームにAPI料金で請求される場合があることと、未課金ユーザーには30日ごとに5ドル分のクレジットがあることを表示しており、告知の期限付き無料提供との適用関係は確認できない。投稿者が述べた速度評価・一括制作向けとの評価は独立検証されていない。"
type: "article"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/soxiumeter82143/status/2129893703472808101"]
fetched_at: "2026-12-07T13:28:49.197654+00:00"
---

# Vercel AI GatewayでFish Audio S3 Pro／Transcribe 2 Proを試す

## テーマ

- Vercel AI Gatewayで利用可能になったFish Audioの音声合成モデルS3 Proと音声文字起こしモデルTranscribe 2 Pro、および告知に掲載された利用方法。

## 著者の主張

- Vercelの公式告知は、両モデルが2026年12月31日まで無料と説明している。S3 Proはテキスト読み上げモデルで、告知では従来のS2モデルより低遅延で、より自然かつ正確な音声を生成し、従来のFish Audioの音声を使えるとしている。Transcribe 2 Proは録音音声の文字起こし、話者識別、単語単位のタイムスタンプ付き区間を提供すると説明されている。これは告知上の機能・比較説明であり、独立した性能評価ではない。

## 裏取り・注意点

- 公式告知の手順は、Vercelのモデルページを開き、対象モデルを選び、ブラウザー上でテキストまたは音声を送るというもの。告知にはAI SDKを使うコード例もあり、音声合成ではgenerateSpeechにfish-audio/s3-proとテキストを指定して音声を書き出し、文字起こしではtranscribeにfish-audio/transcribe-2-proと音声データを渡して結果を読む。告知はfish-audio/s3-pro-freeを低速で遅延・稼働時間の保証がないバッチ向けエンドポイントとして説明するが、投稿者の「無料配音线路」と実際のPlaygroundの接続先が同じかは確定できない。モデルページには通常のAPI料金請求と未課金ユーザー向け30日ごとの5ドル分クレジットの表示もあるため、期限付き無料提供との適用関係や上限は不明。実機での利用・品質・速度は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式告知（2026-12-02）: https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free
S3 Pro公式モデルページ: https://vercel.com/ai-gateway/models/fish-audio/s3-pro
Transcribe 2 Pro公式モデルページ: https://vercel.com/ai-gateway/models/fish-audio/transcribe-2-pro

## 変更履歴

- 2026-12-07: 初回登録
