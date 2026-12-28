---
name: "Vercel AI Gateway Auto Routing"
genre: "article"
url: "https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway"
published: "2026-12-26"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/vzcode/status/2137370480835260855"]
fetched_at: "2026-12-28T03:23:11.920692+00:00"
---

# Vercel AI Gateway Auto Routing

## テーマ

- Vercel AI GatewayのAuto Routing（パブリックベータ）について、モデル選択、キャッシュを考慮したセッション継続、導入方法と利用条件を説明する公式記事。

## 著者の主張

- 記事によると、`vercel/decision` がリクエストをLight、Standard、Advanced、Frontierの4段階に分類し、各段階で候補モデルを能力優先、推定キャッシュ調整後価格を次点として選ぶ。`vercel/decision` 自身はプロンプトに回答しない。`vercel/auto` は自動キャッシュとセッション親和性を使い、キャッシュが有効な間は会話やツール結果を同じモデル・プロバイダーに保つ仕組みを説明している。

導入例はモデルIDに`vercel/auto`を指定する方法。記事はAI SDK 6以降、OpenAI Chat Completions API、OpenAI Responses API、Anthropic Messages APIへの対応を記載。ルーティング追加料金はなく、実際に応答するモデルの通常トークン料金と、実行された場合の`vercel/decision`呼び出し料金がかかるとしている。BYOKは未対応と記載。

## 裏取り・注意点

- ここに記載した仕組み・対応API・料金・制約はVercel公式記事の記述であり、独立した性能測定や実運用での再現確認ではない。記事は公開ベータとして案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式記事「Auto Routing is now available on AI Gateway」：https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway

## 変更履歴

- 2026-12-28: 初回登録
