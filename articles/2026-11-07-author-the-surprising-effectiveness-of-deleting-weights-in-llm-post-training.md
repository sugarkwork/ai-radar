---
name: "The Surprising Effectiveness of Deleting Weights in LLM Post-Training"
genre: "article"
url: "https://arxiv.org/abs/2611.10866"
published: "2026-11-07"
flags: ["unverified"]
risk_notes: "性能や忘却に関する数値は論文著者の報告であり、独立再現を確認していない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120427139329556891"]
fetched_at: "2026-12-02T05:26:00.430945+00:00"
---

# The Surprising Effectiveness of Deleting Weights in LLM Post-Training

## テーマ

- LLMのポストトレーニングで変更する重みを少数に抑えるDeletion Tuningを提案する研究論文。事前学習済み重みを固定し、Transformerブロックのgate projectionに対する二値マスクを学習する。

## 著者の主張

- 著者らは、重みの0.05%未満をゼロ化することで、強化学習（検証可能報酬）、教師あり微調整、オンポリシー蒸留の3設定で、モデル規模が大きい場合に全重み微調整に匹敵する結果を得たと報告する。また、学習したマスクは対応する全重み微調整チェックポイントより数百〜数千倍小さく、強化学習時の既存タスク性能の低下も少ないと主張する。

## 裏取り・注意点

- arXivの論文概要と著者らの公式GitHubリポジトリで、手法の概要、対象設定、訓練・評価スクリプト、学習済みマスクの案内を確認した。リポジトリにはマスクをベースモデルへ適用し、削除対象の重みをゼロにしてTransformersまたはvLLMで読み込める形式に保存する手順も記載されている。性能・忘却の結果は著者らの実験報告であり、独立した再現結果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2611.10866
公式コード・手順: https://github.com/agentic-learning-ai-lab/deleting-weights

## 変更履歴

- 2026-12-04: 初回登録
