---
name: "Best Free LLM API With No Credit Card (December 2026): 5 Providers Ranked by Real Limits"
genre: "article"
url: "https://medium.com/@tonybobyone/best-free-llm-api-with-no-credit-card-december-2026-5-providers-ranked-by-real-limits-1d655cc342a4"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "記事はGroqの主要モデルについて30 RPM・1,000 RPDと述べているが、確認したGroq公式のFree Plan表では対象モデルの値は10 RPM・100 RPD。記事記載の200,000 TPD・8,000 TPMは公式表と一致する。無料利用時にカード登録が不要かどうかは、確認した公式資料では明記を確認できなかった。記事の比較・実用性は独立に検証していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wuyu6663/status/2134105387062460417"]
fetched_at: "2026-12-22T16:12:04.179988+00:00"
---

# Best Free LLM API With No Credit Card (December 2026): 5 Providers Ranked by Real Limits

## テーマ

- Groq、Google Gemini、OpenRouter、Cloudflare Workers AI、Cohereの無料枠やAPI利用上限を比較する記事。Groqについてはモデルごとの日次トークン枠、分あたりの上限、429時のフォールバック利用を紹介している。

## 著者の主張

- 著者はGroqの主要モデルごとに200,000 tokens/dayの枠があり、モデルを分けて使えば無料容量を広げられると述べる。また、Groqを最も日次容量の大きい選択肢として挙げ、CloudflareやOpenRouterへの429時フォールバックを提案している。これは記事著者の比較・推奨内容であり、独立した実測結果として扱わない。

## 裏取り・注意点

- Groq公式QuickstartにはAPIキーを作成し、環境変数GROQ_API_KEYに設定してAPIを呼び出す手順が掲載されている。公式Rate Limits表では記事と同じ200K TPD・8K TPMを確認できた一方、記事が示す30 RPM・1,000 RPDではなく、確認時の表では対象モデルは10 RPM・100 RPD。公式Billing FAQはFreeからDeveloper tierへ上げる際に支払方法が必要とするが、無料枠の利用開始にカードが必要かは確認した資料だけでは確定できない。上限は変更され得るため、利用時に組織アカウントの最新limitsを確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://medium.com/@tonybobyone/best-free-llm-api-with-no-credit-card-december-2026-5-providers-ranked-by-real-limits-1d655cc342a4
Groq Quickstart: https://console.groq.com/docs/quickstart
Groq Rate Limits: https://console.groq.com/docs/rate-limits
Groq Billing FAQs: https://console.groq.com/docs/billing-faqs

## 変更履歴

- 2026-12-22: 初回登録
