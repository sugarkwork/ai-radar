---
name: "What pass@k Cannot Measure: Evaluating Diversity and Capability Retention after Post-Training"
genre: "eval"
url: "https://arxiv.org/abs/2610.07405"
published: "2026-10-05"
flags: ["unverified"]
risk_notes: "結果は論文内の実験・分析に基づく著者報告。集計差は記述的で、提案指標の実用上の優位性は確立されていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136155518615896194"]
fetched_at: "2026-12-24T18:48:08.313106+00:00"
---

# What pass@k Cannot Measure: Evaluating Diversity and Capability Retention after Post-Training

## テーマ

- Pass@kだけでは捉えにくい、ポストトレーニング後の推論の多様性と能力保持を評価する研究。

## 著者の主張

- 著者らはQwen2.5-1.5B-InstructをGRPOおよび rejection-sampling fine-tuning（RFT）でポストトレーニングし、GSM8KとMATH-500で比較したと報告。GSM8KではGRPOの正解解答の語彙的多様性がRFTより11〜15%低かった一方、pass@8とpass@32では一貫した勝者がなかったという。さらに、成功した推論機構の多様性を捉えるRD-pass@kと、成功モードの有効数の期待値を扱うRE-pass@kを提案している。著者ら自身、集計差は記述的であり、提案指標が既存のカバレッジ指標より実用上優れるとは確立されていないと述べる。

## 裏取り・注意点

- arXivの論文ページで公開日、版、要旨、著者による結果の限定を確認。ここに記した実験結果は論文の著者報告で、独立した再現確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2610.07405

## 変更履歴

- 2026-12-24: 初回登録
