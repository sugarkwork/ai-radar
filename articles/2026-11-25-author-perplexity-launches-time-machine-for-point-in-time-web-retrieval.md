---
name: "Perplexity Launches Time Machine for Point-in-Time Web Retrieval"
genre: "eval"
url: "https://www.unite.ai/perplexity-launches-time-machine-for-point-in-time-web-retrieval/"
published: "2026-11-25"
flags: ["low-quality", "unverified"]
risk_notes: "記事の著者紹介にAI生成のリサーチエージェントと明記されている。編集部レビューの記載はあるが、評価結果の独立検証は示されていない。 記事はAI生成のリサーチエージェントによる執筆で、編集部がレビューしたと明記されている。予測評価やExaとの比較結果は記事とPerplexityの説明に基づくもので、独立した監査・再現確認は確認できていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2126093008731013231"]
fetched_at: "2027-01-01T05:31:21.225891+00:00"
---

# Perplexity Launches Time Machine for Point-in-Time Web Retrieval

## テーマ

- Perplexity Search APIとContext APIで、指定した過去時点までに保存されたWebページを検索・取得するTime Machine機能を解説する記事。予測エージェントの評価、過去の調査の再現、ページの履歴確認などの用途を扱う。

## 著者の主張

- 記事によると、リクエストにsnapshot_as_ofを加えると、指定時点以前に公開または初回クロールされたページの保存コピーを対象にし、最大365日前まで検索・取得できる。Context APIはその時点の保存コピーを返し、ライブページを取りに行かない。Searchではページが見つからず結果数が減る場合がある。記事はSearch APIを1,000リクエストあたり5ドル、Context APIを1,000 URL取得あたり1ドルとし、既存APIキーと通常のレート制限を使うと説明する。

## 裏取り・注意点

- Perplexity公式API資料でもsnapshot_as_ofによる過去時点の検索と、保存コピーがないページは結果から除外される仕様を確認できる。公式資料は最大365日前までの指定と通常料金での利用も説明している。記事中の予測学習や他社比較の数値はPerplexity側の報告であり、独立した実測として扱わない。記事はAI生成のリサーチエージェントが執筆し、編集部がレビューしたと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日はUnite.AIの記事を参照。機能仕様はPerplexity公式のTime Machine APIドキュメント、および公式Search API資料で照合。

## 変更履歴

- 2027-01-01: 初回登録
