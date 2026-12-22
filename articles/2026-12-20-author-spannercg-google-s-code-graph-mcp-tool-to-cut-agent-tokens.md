---
name: "SpannerCG: Google's code graph MCP tool to cut agent tokens"
genre: "article"
url: "https://www.codebeast.ai/blog/spannercg-code-graph-coding-agents"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "記事の内容と手順は掲載元の記述に基づくもので、こちらでは実用性・再現性を確認していない。費用や導入条件などは記事中の説明範囲に限られ、環境ごとの詳細は公式資料で確認が必要。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135017735012909087"]
fetched_at: "2026-12-22T19:30:28.686885+00:00"
---

# SpannerCG: Google's code graph MCP tool to cut agent tokens

## テーマ

- GoogleのSpannerCGを、コーディングエージェント向けコードグラフとMCPツールとして紹介し、機能、導入上の考慮点、試用方法を説明する記事。

## 著者の主張

- 記事は、SpannerCGがコードのシンボルや呼び出し関係などをグラフ化し、エージェントがコードを調べる手段として使えると説明している。また、Googleが内部A/Bテストで報告したトークン最大50%減・ツール呼び出し最大65%減を紹介している。これらはGoogle側の報告として扱い、一般環境で確認された効果とはしない。記事はローカル評価の例として `spannercg setup --backend omni` を挙げている。

## 裏取り・注意点

- 記事に記載された手順・説明自体をナレッジ記事の出典とする。機能や効果の記述は著者および記事が引用するGoogle側の主張であり、独立した実測結果ではない。今回、CodeBeast記事本文はWeb取得で直接開けず、検索結果に表示された記事情報と抜粋で公開日・記載内容を確認した。実際のセットアップや記事の再現性は未確認。Google公式資料にはSpannerCGの公式手順と機能説明があるが、それらをCodeBeast記事の記述として混同しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- CodeBeast記事（記事ページの検索結果抜粋で公開日と内容を確認）。機能・手順の公式照合先：Google Cloud Blog https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner 。

## 変更履歴

- 2026-12-22: 初回登録
