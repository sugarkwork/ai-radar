---
name: "Atto: Rethinking Compact Embedding Models"
genre: "article"
url: "https://huggingface.co/blog/neuml/introducing-atto"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "記事の評価値は記事内の報告で、独立した再現確認はしていない。学習基盤に英語Wikipediaを使ったとの記載はあるが、利用者の入力言語別の対応範囲はこの記事から確認できない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/rS_alonewolf/status/2126646285419573387"]
fetched_at: "2026-11-28T13:21:12.512119+00:00"
---

# Atto: Rethinking Compact Embedding Models

## テーマ

- NeuMLによる、パラメータ効率を探るコンパクトな文書検索・埋め込みモデル群Attoの紹介。dense、sparse、ColBERT形式のモデル、構成、学習、BEIRデータセットでの評価を説明している。

## 著者の主張

- 記事によると、Attoは840パラメータのColBERT構成から数千万パラメータのモデルまでを含む。840パラメータのcolbert-atto-840-8dは、ArguAna、NFCorpus、SciFactの平均検索スコアが0.3139で、記事内のBERT Hash Femto（243K、0.2065）およびPico（442K、0.2947）を上回ったと報告されている。

## 裏取り・注意点

- 記事は評価対象をBEIRのArguAna、NFCorpus、SciFactとし、スコアをndcg@10と説明している。840パラメータ構成は通常の単一ベクトルdense埋め込みではなく、トークン表現を保持するColBERT形式。記事自身も、異なる検索アーキテクチャ間の比較であり、パラメータ数だけでは文書表現の保存、索引、late-interactionの計算コストを表せないと注意している。評価値とモデル特性は記事内の報告として記載し、独立実測とは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NeuML, “Atto: Rethinking Compact Embedding Models” (2026-11-19). https://huggingface.co/blog/neuml/introducing-atto

## 変更履歴

- 2026-12-04: 初回登録
