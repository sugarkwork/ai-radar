---
name: "Perplexity Launches Monitor API to Automate Web Change Detection"
genre: "article"
url: "https://www.unite.ai/perplexity-launches-monitor-api-to-automate-web-change-detection/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "記事中の比較評価はPerplexityによる報告であり、独立した性能検証は確認できない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2122832984462315668"]
fetched_at: "2026-12-23T08:43:29.130583+00:00"
---

# Perplexity Launches Monitor API to Automate Web Change Detection

## テーマ

- Web検索や指定ページの変更を定期監視し、関連する更新をアプリやエージェントへ渡すPerplexity Monitor APIの解説。

## 著者の主張

- Aiden Crossは、検索結果の重複除去、変更検出、関連度判定、通知をまとめて扱える点を紹介している。検索監視は1クエリ、ページ監視は最大10 URLを対象とする。Perplexityは60トピックを使った8時間の比較評価で良好な結果を得たと報告している。

## 裏取り・注意点

- 公式文書ではSearch、Pageに加えてAgent監視も案内されている。Searchは成功1,000実行あたり1ドル、Pageは成功実行で課金対象となった1,000 URLあたり1ドル。AgentはAgent API料金が適用される。公式ブログにはAPIキーを使った作成例がある。Webhookは署名付きで、受信側は重複や順不同を考慮する必要がある。ゼロデータ保持を要求する組織には利用制限がある。比較評価の優位性は提供者の報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unite.AIの原記事、Perplexity公式発表、Monitor API公式文書、公式料金表。

## 変更履歴

- 2026-12-23: 初回登録
