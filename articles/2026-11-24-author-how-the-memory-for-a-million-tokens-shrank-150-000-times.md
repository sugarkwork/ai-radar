---
name: "How the memory for a million tokens shrank 150,000 times"
genre: "article"
url: "https://three.dev/blog/how-the-memory-for-a-million-tokens-shrank"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "記事が示す各モデルのKVキャッシュ容量や品質影響について、独立した実機測定・検証は確認していない。記事の数値・評価は著者の説明として読むこと。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2125805246991499732"]
fetched_at: "2026-12-30T11:03:43.230855+00:00"
---

# How the memory for a million tokens shrank 150,000 times

## テーマ

- LLMの長いコンテキストで必要となるメモリ、とくにAttentionのスコア表とKVキャッシュの削減技術を、Llama 1 65BからDeepSeek-V4.1-Flashまでのモデルを例に解説する。

## 著者の主張

- 著者は、FlashAttentionによるスコア表の削減に続き、Grouped-Query Attention（GQA）、Multi-Head Latent Attention（MLA）、KVキャッシュ量子化、近接トークンの統合、複数レイヤー間でのキャッシュ共有がメモリ使用量を減らしたと説明する。記事中の試算では、100万トークン時の必要メモリはLlama 1 65Bの約130.5 TBからDeepSeek-V4.1-Flashの890 MBまで減る。量子化や情報の統合・共有に伴う品質上の代償についても著者が説明している。

## 裏取り・注意点

- これはthree.dev共同創業者兼CTOのXimo Guanterによる解説記事であり、上記のモデル別容量や品質影響は記事内の計算・著者の説明として掲載する。FlashAttention、各モデル論文等への参照リンクは記事にあるが、この確認では記事の計算や効果を独立に再測定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [three.dev: How the memory for a million tokens shrank 150,000 times](https://three.dev/blog/how-the-memory-for-a-million-tokens-shrank)

## 変更履歴

- 2026-12-30: 初回登録
