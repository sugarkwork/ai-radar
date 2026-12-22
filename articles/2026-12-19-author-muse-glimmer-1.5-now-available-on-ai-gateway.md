---
name: "Muse Glimmer 1.5 now available on AI Gateway"
genre: "article"
url: "https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway"
published: "2026-12-19"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2134500685773148645"]
fetched_at: "2026-12-21T09:59:29.835407+00:00"
---

# Muse Glimmer 1.5 now available on AI Gateway

## テーマ

- Vercel AI GatewayでMeta Muse Glimmer 1.5を利用する方法。AI SDKのstreamTextでモデルIDに meta/muse-glimmer-1.5 を指定する。Claude Code、Codex、Cursor等については、最新のVercel CLIで npx vercel@latest ai-gateway setup を実行し、エージェント側で同モデルを選択する手順を案内している。

## 著者の主張

- Jerilyn Zheng、Zachary Chenによると、30Bの密なオープンウェイトモデルで、1.0からコンテキストが131Kから1Mトークンに拡大。テキスト・画像・動画入力、ツール呼び出し、構造化出力、プロンプトキャッシュをサポートする。コーディングと複数段階のエージェントタスクの改善、推論過程の短縮、ツール呼び出し回数の減少を報告している。Gatewayはプロバイダー料金への上乗せと推論のプラットフォーム料金がないと説明している。

## 裏取り・注意点

- unverified。実用・再現性は未確認。VercelのモデルページはDeepInfra提供、コンテキスト1,048,576トークン、PDFを含む入力と暗黙的なキャッシュを記載。料金は100万トークン当たり入力0.30 USD、出力1.20 USD、キャッシュ入力0.04 USD。従量課金モデルで、未決済の無料ユーザーには30日ごとに5 USDのクレジットが付与されるとの記載がある。認証はGateway APIキーまたはOIDCトークン。カード要否は今回確認した資料では不明。性能改善は著者の報告であり、独立測定は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel Changelog https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway （2026-12-19公開）
Vercelモデル詳細・料金 https://vercel.com/ai-gateway/models/meta/muse-glimmer-1.5

## 変更履歴

- 2026-12-22: 初回登録
