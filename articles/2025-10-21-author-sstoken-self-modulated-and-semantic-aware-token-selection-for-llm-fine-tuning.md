---
name: "ssToken: Self-modulated and Semantic-aware Token Selection for LLM Fine-tuning"
genre: "article"
url: "https://arxiv.org/abs/2510.18250"
published: "2025-10-21"
flags: ["unverified"]
risk_notes: "性能向上と学習効率に関する記述は論文著者の実験報告。独立した再現・実用環境での動作は未確認。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138332978841362940"]
fetched_at: "2026-12-30T21:23:47.209760+00:00"
---

# ssToken: Self-modulated and Semantic-aware Token Selection for LLM Fine-tuning

## テーマ

- LLMの教師ありファインチューニング（SFT）におけるトークン単位のデータ選択。

## 著者の主張

- 著者らはssTokenを提案し、現行モデルと履歴モデルのトークンごとの損失差を自己調整の信号として使う方法と、attentionに基づき文脈上の意味的な重要度を推定する方法を組み合わせると説明している。著者らは、複数のモデル系列・規模で行った実験において、各方式単独でも全データでのファインチューニングを上回り、組み合わせると既存のトークン選択手法も上回ったと報告している。

## 裏取り・注意点

- 論文ページで公開日と要旨を確認。実験結果は著者らの報告であり、独立した再現や実用環境での動作確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2510.18250

## 変更履歴

- 2026-12-30: 初回登録
