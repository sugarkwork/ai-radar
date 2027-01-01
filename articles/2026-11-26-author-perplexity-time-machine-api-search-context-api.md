---
name: "Perplexity Time Machine API：Search・Context APIで過去時点のウェブを参照"
genre: "article"
url: "https://emergent.sh/news/perplexity-time-machine-api-launches-point"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "予測評価の改善値（約90%から約25%など）はEmergent記事がPerplexityの内部評価として紹介した数値で、独立検証は確認できていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2126093008731013231"]
fetched_at: "2027-01-01T05:31:49.306808+00:00"
---

# Perplexity Time Machine API：Search・Context APIで過去時点のウェブを参照

## テーマ

- PerplexityのSearch APIとContext APIで、指定した過去時点のウェブページ保存コピーを検索・取得するTime Machine機能を紹介する記事。

## 著者の主張

- 記事は、`snapshot_as_of`で過去の時点を指定でき、最大365日前までの保存コピーを使えると説明する。Search APIでは検索結果、Context APIではURLの本文取得に適用される。予測評価などで後から得られた情報が混入するのを抑える用途を挙げ、料金はSearch APIが1,000リクエストあたり5ドル、Context APIが1,000 URL取得あたり1ドルで過去指定による追加料金はないと記載している。記事中の学習・評価改善値はPerplexityによる内部評価としての紹介である。

## 裏取り・注意点

- Perplexity公式資料は、`snapshot_as_of`がSearch APIとContext APIで利用でき、最大365日前までのRFC 3339日時を指定する仕様を確認している。Context APIは該当時点の保存コピーを返し、利用可能なコピーがない場合は内容なしとなる。公式料金ページはSearchを成功リクエスト1,000件あたり5ドル、Contextを成功取得URL 1,000件あたり1ドルと記載する。公式ChangelogにはTime Machineリクエストの上限としてUsage Tier 0〜5で各API合計50件とある。記事の評価改善値は独立実測として確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：[Perplexity Time Machine API Launches Point-in-Time Search](https://emergent.sh/news/perplexity-time-machine-api-launches-point)
公式仕様：[How Search Works](https://docs.perplexity.ai/docs/search/overview)、[Perplexity Changelog](https://docs.perplexity.ai/docs/resources/changelog)
公式料金：[Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)

## 変更履歴

- 2027-01-01: 初回登録
