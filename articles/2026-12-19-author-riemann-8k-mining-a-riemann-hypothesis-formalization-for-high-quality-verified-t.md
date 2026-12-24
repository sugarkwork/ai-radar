---
name: "Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data"
genre: "article"
url: "https://arxiv.org/abs/2612.32252"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "データセット作成手順とベンチマーク結果は論文著者の報告。独立した再現・実用性の確認は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2135852531658129689"]
fetched_at: "2026-12-24T10:29:07.879505+00:00"
---

# Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data

## テーマ

- リーマン予想のLean形式化に含まれる証明過程を、形式検証済みの数学推論学習データに変換する手法を扱う論文。

## 著者の主張

- 著者らは、Leanライブラリの証明を任意の段階まで再生して得られる目標と利用可能な事実から、中間定理・未完了証明を学習問題化し、4つの教師モデルの解答をLeanで元の命題に対して検証すると説明する。論文要旨では、8058件・4139定理のRiemann-8Kを作成し、3つのオープンウェイトモデルを4つの公開ベンチマークで評価したと報告。Qwen3.8-27BについてminiF2Fのpass@4が39.34%から70.49%、ProofNetが8.60%から22.04%に上がったとしている。これらは論文著者による手法・実験結果の報告。

## 裏取り・注意点

- arXivの論文ページで要旨、著者、投稿日を確認。具体的な方法と数値は同ページの要旨に記載されている。独立した再現や実用性は未確認であり、結果は著者報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.32252

## 変更履歴

- 2026-12-24: 初回登録
