---
name: "Ruri v2 and v3: Scaling Synthetic Training Data for Japanese Text Embeddings"
genre: "article"
url: "https://arxiv.org/abs/2612.45014"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/peony__snow/status/2137852683415658766"]
fetched_at: "2026-12-29T15:35:35.160127+00:00"
---

# Ruri v2 and v3: Scaling Synthetic Training Data for Japanese Text Embeddings

## テーマ

- Ruri v2・v3の開発を扱う論文。日本語のテキスト埋め込みモデル向けに合成データを構築し、対照学習に利用する方法を報告している。

## 著者の主張

- 著者らによると、v2では異なるデータセットで事前学習した2モデルのマージにより検索性能が改善した。v3では日本語Web文書から検索クエリを生成し、英語テキスト対を日本語に翻訳するなどして、対照事前学習用に約2億1600万ペアを用意した。ModernBERT-Jaの採用で最大入力長を512から8192トークンに延長したと報告している。

## 裏取り・注意点

- 論文の要旨に記載された開発方法と評価結果を確認した。著者らの評価では、使用したJMTEBの16データセットにおけるv3 310Mの平均スコアは77.24。性能値は著者による報告であり、実用環境での効果や再現性は独立に検証していない。

対応言語: Ruri v2・v3は日本語のテキスト埋め込みを対象とする。その他の言語の対応範囲は不明。（出典: https://arxiv.org/abs/2612.45014）
日本語対応: Ruri v2・v3は日本語テキストの埋め込みに対応する。（出典: https://arxiv.org/abs/2612.45014）

## 出典

- [論文：arXiv](https://arxiv.org/abs/2612.45014)（Hayato Tsukagoshi、Ryohei Sasano、2026年12月28日提出）。

## 変更履歴

- 2026-12-29: 初回登録
