---
name: "How Far Should Unlearning Go? Reference-Calibrated Unlearning for Large Language Models"
genre: "article"
url: "https://arxiv.org/abs/2612.03711"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "評価結果は論文著者による報告であり、独立した再現確認は未実施。実用環境での効果や再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136156542298648902"]
fetched_at: "2026-12-24T18:47:22.256839+00:00"
---

# How Far Should Unlearning Go? Reference-Calibrated Unlearning for Large Language Models

## テーマ

- 大規模言語モデルのunlearningで、対象データの影響を弱める更新を続けると、対象の応答傾向がretain-onlyモデルより下がるdistributional overshootが起きうる問題を扱う。

## 著者の主張

- 著者らはReference-Calibrated Unlearningを提案する。凍結したbase modelをproxyとして使うか、retain setでLoRA適応した参照モデル（LRC）を構築し、Reference-Guided Early Stopping（RGES）でモデルと参照モデルの行動差を追跡してチェックポイントと停止時点を選ぶ。Reference-Guided Distillation（RGD）は参照モデルの予測を更新時の教師信号に使う。論文の要旨では、Base-guided RGESがTOFUの6設定中4設定で最終チェックポイントより平均Forget Qualityを改善し、LRC選択チェックポイントがTOFUとMUSE-Newsの8比較すべてで平均forget-setスコアを改善した一方、TOFUでは平均utilityが最終チェックポイントを下回ったと報告している。

## 裏取り・注意点

- 手法と評価結果の根拠は論文本文・要旨に記載された著者報告。独立実装や第三者による再現、実用環境での有効性は確認していないため、実用性・再現性は未確認。結果は論文記載のTOFUおよびMUSE-News評価範囲に限って解釈する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（v1公開日 2026-12-02、v2改訂 2026-12-23）。

## 変更履歴

- 2026-12-24: 初回登録
