---
name: "Kimi K3.2 Flash now available on AI Gateway"
genre: "article"
url: "https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-ai-gateway"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "記事の性能・用途に関する記述はVercelによる説明で、独立した評価ではない。記事はAPIキーやCLIのセットアップを案内するが、アカウント作成・支払い手段の詳細条件までは説明していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yooztech/status/2136585577831301264"]
fetched_at: "2026-12-26T00:48:18.924180+00:00"
---

# Kimi K3.2 Flash now available on AI Gateway

## テーマ

- Moonshot AIのKimi K3.2 FlashをVercel AI Gateway経由で利用する方法と、モデルの料金を紹介する公式Changelog記事。

## 著者の主張

- Vercelは、モデルが1Mトークンのコンテキストを持ち、コーディング、推論、エージェント用途向けだと説明している。記事記載の料金は入力100万トークンあたり$0.30、出力100万トークンあたり$1.20、キャッシュ入力は100万トークンあたり$0.006。著者はAI Gatewayに推論のマークアップとプラットフォーム料金がないと説明している。

## 裏取り・注意点

- 記事にはAI SDKでのモデル指定例と、Claude Code、Codex、Cursor等から使うための手順として `npx vercel@latest ai-gateway setup` が掲載されている。VercelのモデルページでもモデルID、1Mコンテキスト、入力・出力料金を確認。モデルページではこのモデルはAI Gatewayの無料枠対象外で、利用には購入済みAI Gateway Creditsが必要と案内されている。無料枠の$5/月は無料枠対象モデル向けであり、このモデルの無料利用を意味しない。APIキーまたはOIDCトークンでの認証が案内されている。料金や性能は掲載資料の説明であり、独立実測はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式記事: https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-ai-gateway
Vercel AI Gatewayモデルページ: https://vercel.com/ai-gateway/models/moonshotai/kimi-k3.2-flash
Vercel AI Gateway料金説明: https://vercel.com/docs/ai-gateway/pricing

## 変更履歴

- 2026-12-26: 初回登録
