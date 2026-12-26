---
name: "Pre-training LLM without Learning Rate Decay Enhances Supervised Fine-Tuning"
genre: "article"
url: "https://arxiv.org/abs/2603.16127"
published: "2026-03-17"
flags: ["unverified"]
risk_notes: "unverified：論文の実験結果・著者の解釈を独立に再現確認していない。著者らは1B・8Bモデルの実験で、warmup後に学習率を一定に保つWSOが減衰スケジュールよりSFT後の性能で優れたと報告している。適用範囲や実用上の再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132829886977089631"]
fetched_at: "2026-12-26T08:43:44.977766+00:00"
---

# Pre-training LLM without Learning Rate Decay Enhances Supervised Fine-Tuning

## テーマ

- LLMの事前学習で使う学習率スケジュールが、教師ありファインチューニング（SFT）後の性能にどう関係するかを調べた研究。

## 著者の主張

- 著者らは、warmup後に学習率を減衰させず一定に保つWarmup-Stable-Only（WSO）を、1B・8Bパラメータモデルで減衰型スケジュールと比較した。論文の要旨では、事前学習後の指標では減衰型が良い場合もある一方、SFT後の性能ではWSOが一貫して上回り、mid-trainingやover-trainingの条件でも傾向が見られたと報告している。これは著者らの実験結果と解釈であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページで題名、要旨、著者、投稿日を確認。論文の結果は独立に再現確認しておらず、実用上の再現性や他のモデル・学習条件への一般化は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2603.16127)

## 変更履歴

- 2026-12-26: 初回登録
