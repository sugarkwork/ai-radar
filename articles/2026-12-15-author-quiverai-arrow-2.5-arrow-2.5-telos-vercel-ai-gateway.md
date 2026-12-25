---
name: "QuiverAI Arrow 2.5 / Arrow 2.5 Telos の Vercel AI Gateway 提供告知"
genre: "article"
url: "https://vercel.com/changelog/quiverai-arrow-2-5-and-arrow-2-5-telos-now-available-on-ai-gateway-for-free"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "Arrow 2.5の無料提供は告知上2026-12-18まで。現在の料金・無料枠の適用状態はこの告知だけでは確認できない。記事記載の機能・手順について実用性や再現性の独立確認はない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/lightstar119941/status/2133168704443568395"]
fetched_at: "2026-12-25T22:24:52.493046+00:00"
---

# QuiverAI Arrow 2.5 / Arrow 2.5 Telos の Vercel AI Gateway 提供告知

## テーマ

- QuiverAI Arrow 2.5とArrow 2.5 TelosをVercel AI Gatewayから利用する方法と、告知時点のモデル機能・無料提供期間。

## 著者の主張

- Vercelは両モデルをプレビュー版として紹介し、テキスト・画像・既存SVGコードからSVGを生成、編集、ベクター化、アニメーション化できると説明。両モデルは131KトークンのコンテキストとSVGアイコン生成・編集、tool calling、prompt caching、reasoningに対応すると記載。Arrow 2.5は既存SVGを参照して色や線端、角形状を合わせたアイコンを作成できるとしている。告知ではArrow 2.5を2026-12-18まで無料と案内。

## 裏取り・注意点

- 公式ページの例ではAI SDKのstreamTextでmodelに`quiverai/arrow-2.5`を指定し、SVGアイコン生成プロンプトを渡す。対応コーディングエージェントは`npx vercel@latest ai-gateway setup`で接続後、モデルIDを選ぶ手順も記載。これらは告知ページに載る手順であり、実用性・再現性は独立確認していない。無料提供期限は告知時点の情報で、現在の料金・無料枠の状態を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式告知: https://vercel.com/changelog/quiverai-arrow-2-5-and-arrow-2-5-telos-now-available-on-ai-gateway-for-free

## 変更履歴

- 2026-12-25: 初回登録
