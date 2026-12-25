---
name: "Purified OPSD: On-Policy Self-Distillation Without Losing How to Think"
genre: "article"
url: "https://arxiv.org/abs/2607.02234"
published: "2026-07-02"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136363442671943704"]
fetched_at: "2026-12-25T08:29:55.765973+00:00"
---

# Purified OPSD: On-Policy Self-Distillation Without Losing How to Think

## テーマ

- 長い推論過程を生成するLLM向けの自己蒸留手法。参照解答に由来する教師信号を分離し、PMIに基づく目標分布を構成するOPSD-PMIを提案する。

## 著者の主張

- 著者らは、通常のOPSDでは参照解答固有の近道を暗記する方向に学習が偏ると分析する。問題と参照解答を与えた教師、参照解答だけの教師、問題だけの基準モデルの予測を比較し、対数確率差を基準分布に反映して蒸留目標を作る。4モデル・2データセットで通常のOPSDと基準モデルを上回ったと報告している。

## 裏取り・注意点

- 論文3.2節に生成、対数確率差の計算、中心化、ソフトクリッピング、目標分布の構成、損失計算の手順がある。4節には比較条件とアブレーションがある。性能改善は著者の実験報告。反省的推論の維持については、不確実性を示す語句の出現傾向も指標としており、推論能力全般の維持を直接証明するものではない。初回投稿日は2026-07-02、参照したv2の改訂日は2026-12-24。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文情報 https://arxiv.org/abs/2607.02234 と著者本文v2 https://arxiv.org/html/2607.02234v2

## 変更履歴

- 2026-12-25: 初回登録
