---
name: "「部長が課長に報告した」と「課長が部長に報告した」は似ている？ Sarashina3 embedding で確かめてみた"
genre: "article"
url: "https://qiita.com/KananK_AI/items/ab0e0855ba66889d886a"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事中の正答率や比較結果は著者が報告した検証結果で、独立した再現・実測は未確認。実運用の文書検索精度については記事内でも別途検証が必要とされている。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/FQCme1/status/2134829264369525219"]
fetched_at: "2026-12-21T05:28:20.309985+00:00"
---

# 「部長が課長に報告した」と「課長が部長に報告した」は似ている？ Sarashina3 embedding で確かめてみた

## テーマ

- Sarashina3 embeddingで日本語文の意味的類似度を比較し、登場人物の役割、語順、言い換え、ベクトル次元数、APIのtask_typeによって二択判定がどう変わるかを調べる。

## 著者の主張

- 著者の報告では、960問全体の正答率は89.6%。登場人物の役割を入れ替えた文の判定は難しく、語順のみを変更した「誰が誰に」の問題は、SEMANTIC_SIMILARITY設定で120問中22問、RETRIEVAL_QUERYとRETRIEVAL_DOCUMENTの組み合わせで120問中70問だった。これらは著者が用意した問題セットに対する結果であり、一般的な検索精度を示すものではない。

## 裏取り・注意点

- 記事にはSarashina APIへのリクエスト例と、返却ベクトルの先頭k次元を取り出してL2正規化しコサイン類似度を比べるPython例が掲載されている。公式Embeddings API文書でもsarashina3-embedding、1536次元出力、task_typeの用途、コサイン類似度の使用が確認できる。APIキーの取得・設定が必要。掲載手順の実行や著者の集計結果の独立再現は未確認。記事自身が、実業務の文書検索で16次元が十分かは別途検証が必要と明記している。

対応言語: 日本語テキストのembedding利用が公式資料で確認できる。公式資料は日本語処理能力および日本語に強いテキスト埋め込みモデルと説明している。（出典: https://www.sbintuitions.co.jp/blog/entry/2026/07/02/101054）
日本語対応: 日本語入力のembedding対応を公式技術記事で確認。API文書にも日本語の例文がある。（出典: https://docs.sarashina.ai/api-reference/embeddings）

## 出典

- 記事本文・付録: https://qiita.com/KananK_AI/items/ab0e0855ba66889d886a
Sarashina API Embeddings API公式文書: https://docs.sarashina.ai/api-reference/embeddings
SB Intuitions TECH BLOG（Sarashina3 embeddingの技術解説）: https://www.sbintuitions.co.jp/blog/entry/2026/07/02/101054

## 変更履歴

- 2026-12-21: 初回登録
