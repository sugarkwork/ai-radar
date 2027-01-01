---
name: "Multi-step Critic Learning with Density Ratio Based Off-Policy Correction and OOD Action Handling for Offline RL"
genre: "article"
url: "https://arxiv.org/abs/2612.46539"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "arXiv掲載ページと著者の要約に基づく登録。独立した再現・実測結果は確認していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138969124734660934"]
fetched_at: "2027-01-01T13:34:11.010496+00:00"
---

# Multi-step Critic Learning with Density Ratio Based Off-Policy Correction and OOD Action Handling for Offline RL

## テーマ

- オフライン強化学習で、一般的な1-step TD法を越えるmulti-step critic学習を扱う。論文は、importance samplingによるmulti-step off-policy補正の難しさに対し、conditional density ratio estimatorとQ-traceを導入し、さらにOOD行動を考慮する手法Flow Q-trace（FQT）を提案している。

## 著者の主張

- 著者らは、深いmulti-step backupがin-distribution行動上のcritic誤差の最悪寄与を抑え得る一方、OOD行動上の誤差は同様には抑えないと説明する。同じ補正用推定器でOOD行動を点ごとに識別し、critic penalizationとrejection samplingで扱う設計を示し、FQTが複数のオフラインRLタスクで強い性能を示したと報告している。

## 裏取り・注意点

- arXiv掲載の要約と提出履歴を確認。性能に関する記述は著者の報告であり、ここでは独立再現や実測として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.46539

## 変更履歴

- 2027-01-01: 初回登録
