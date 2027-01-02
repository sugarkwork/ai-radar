---
name: "Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions"
genre: "article"
url: "https://math.mit.edu/~drew/shortgrh/"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "検査結果はページ著者が記録した実行結果。著者自身が、機械検査は数学者による証明の理解や、Lean上の定理文が意図する数学的主張と一致するかを保証しないと説明している。公開ページには、readable版の再実行でlean4leanが332 GBを必要とし、128 GB機では完了しなかった記録もある。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/NFT_Chen/status/2126317689480384860"]
fetched_at: "2027-01-02T04:55:22.128922+00:00"
---

# Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions

## テーマ

- 短縮版のRiemann HypothesisおよびDirichlet L-functionsに関するGeneralized Riemann HypothesisのLean 4形式証明について、ビルド、定理文照合、公理確認、カーネル検査の手順と実行記録をまとめた検証資料。

## 著者の主張

- 著者の記録では、readable版とcompact版はLean v4.35.0およびMathlibの指定コミットでビルドされ、5定理の証明が `propext`、`Classical.choice`、`Quot.sound` のみに依存することを確認。`lake comparator --paranoid` では両版の定理文比較・公理確認と複数チェッカーの実行が記載され、compact版は2台で合格。全モジュールのLean kernel replayも両版で合格とされる。再現手順として、指定コミットを取得しLean toolchainのbinをPATHに加え、`lake exe cache get` 後に `lake comparator --paranoid` を実行する方法を示す。

## 裏取り・注意点

- このページ自体が検証手順と結果の一次資料。記載されたビルドやチェッカーの合格はページ著者による実行報告であり、独立した本回答での再実行ではない。著者は、機械検査が証明の数学的理解や、Leanが展開した定理文と一般に意図されるRH/GRHの一致を保証しないと明記している。readable版のparanoid検査はlean4leanに332 GBを要したとされ、128 GB機での再実行は未完了。ページの公開日は本文の引用情報に2026-11-25と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Andrew V. Sutherland, “Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions,” MIT. https://math.mit.edu/~drew/shortgrh/

## 変更履歴

- 2027-01-02: 初回登録
