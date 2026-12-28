---
name: "Flint v1.1 が Vercel AI Gateway で無料利用可能に"
genre: "article"
url: "https://vercel.com/changelog/flint-v1-1-now-available-on-ai-gateway-for-free"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "Vercel AI Gatewayでの無料提供は確認時点の掲載内容で、将来の提供条件は未確認。記事が述べる性能・ツール呼び出し改善は独立検証していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2130656055139131641"]
fetched_at: "2026-12-28T12:44:26.106584+00:00"
---

# Flint v1.1 が Vercel AI Gateway で無料利用可能に

## テーマ

- RecursiveのオープンウェイトMoEコーディングモデル Flint v1.1 が Vercel AI Gateway で利用可能になったことを紹介する公式記事。AI SDK、OpenAI Chat Completions / Responses、Anthropic Messages API、コーディングエージェントからの利用手順を掲載。

## 著者の主張

- Vercelは、Flint v1.1を総39.8B・トークンごとに2.5Bを活性化するモデルと説明し、コードベース調査、バグ修正、機能実装、テスト作成向けとしている。また、前版に比べてターミナルタスク、MCPツール利用、異なるハーネス間の汎化を改善し、実行不能なツール呼び出しエラーを大幅に減らしたと述べる。推論は常時有効で強度を low / medium / high から選べ、入力と出力を合わせたコンテキストは262Kトークン。これらは記事の説明であり独立実測ではない。

## 裏取り・注意点

- Vercelの記事にはモデルID `recursive/flint-v1.1`、AI SDKの呼び出し例、Vercel CLIでのコーディングエージェント設定手順がある。記事およびAI Gatewayモデルページでは利用料なしとされる一方、API利用にはAI Gateway APIキーまたはOIDCトークンによる認証が必要。無料提供の継続期間や利用上限は記事に明記されていない。記事はOpenRouterでの無料ルートを説明していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式記事: https://vercel.com/changelog/flint-v1-1-now-available-on-ai-gateway-for-free
Vercel AI Gatewayモデルページ: https://vercel.com/ai-gateway/models/recursive/flint-v1.1

## 変更履歴

- 2026-12-28: 初回登録
