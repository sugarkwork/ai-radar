---
name: "Hands on with Arcee’s Neo Flash and Neo Lite"
genre: "article"
url: "https://news.sulat.com/2027/01/02/arcee-neo/"
published: "2027-01-02"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2139365210217689349"]
fetched_at: "2027-01-02T15:44:32.736612+00:00"
---

# Hands on with Arcee’s Neo Flash and Neo Lite

## テーマ

- Arcee AIの基盤言語モデルNeo FlashとNeo Liteの構成、およびNeo Flashのループ回数を変えた著者の比較。

## 著者の主張

- 著者は両モデルを4枚のGPUで実行し、Neo Flashを1〜5ループで比較したと報告。記事内の計測では、3ループ時にコード評価とSVGの試行が良好で、ループを増やすと速度が低下した。数学テストでは2ループが3ループを上回ったとも報告している。これらは記事著者の実行結果であり、独立した再現確認ではない。

## 裏取り・注意点

- Arceeの公式発表はNeo Flashを426Bパラメーター、単一通過で7.04B、ループ込みで13.19Bの重み活性化と説明し、中間24層を3回通す構成と記載。Neo Liteの公式モデルカードは206B、512Kコンテキスト、65兆トークンでの学習を記載する。両モデルは指示追従調整済みではなく、プレーンテキスト補完用の基盤モデル。公式の実行例ではNeo LiteのBF16ロード構成を4基のNVIDIA GB300、Python 3.12、CUDA 13.0でテストしたとしている。記事中の速度・ベンチマーク値は著者の報告として区別し、一般的な性能保証とは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文：[Sulat — Hands on with Arcee’s Neo Flash and Neo Lite](https://news.sulat.com/2027/01/02/arcee-neo/)
公式発表：[Arcee AI — Introducing Neo-Flash-Base & Neo-Lite-Base](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base)
公式モデルカード：[Neo-Flash-Base](https://huggingface.co/arcee-ai/Neo-Flash-Base)、[Neo-Lite-Base](https://huggingface.co/arcee-ai/Neo-Lite-Base)

## 変更履歴

- 2027-01-02: 初回登録
