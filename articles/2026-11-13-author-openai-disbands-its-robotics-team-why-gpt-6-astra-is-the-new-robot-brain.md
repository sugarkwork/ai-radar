---
name: "OpenAI Disbands Its Robotics Team: Why GPT-6 Astra Is the New Robot Brain"
genre: "article"
url: "https://explainx.ai/blog/openai-disbands-robotics-team-gpt-6-astra-robots-fortune-2026"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "unverified。記事の評価手順の実用性・再現性は未確認。実機での汎用的な成功を示す証拠は限定的。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2121609122139501033"]
fetched_at: "2026-12-21T08:39:21.609081+00:00"
---

# OpenAI Disbands Its Robotics Team: Why GPT-6 Astra Is the New Robot Brain

## テーマ

- OpenAIのロボティクス研究組織再編と、汎用モデルをロボット制御に適用する評価方法。

## 著者の主張

- Yash Thakkerは、画像・ロボット状態・操作インターフェースを汎用モデルに接続し、専用モデルの学習前に評価する方法を提案。シミュレーションで把持・配置などの単一タスクを選び、最低50試行の成功数を記録する。操作を少数の命令に限定し、各操作後の観測と失敗を記録する。物体位置や照明を変え、判断ごとの遅延も測る。モデル版・シミュレーター・タスクを結果とともに報告する。

## 裏取り・注意点

- FortuneはOpenAI広報担当者が組織再編を説明したと報道。Nvidiaの74.8%対51.0%はシミュレーション結果として報じられている。記事が参照するStationeryBench公開報告では実機200試行中の完全成功はAstra 7/100、MolmoAct2 0/100。採点は操作者による判断で、モデルの学習分布にも制約がある。記事の50試行は著者の評価提案であり、再現済みの結果ではない。記事には11月14日の追記がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事：https://explainx.ai/blog/openai-disbands-robotics-team-gpt-6-astra-robots-fortune-2026
報道：https://fortune.com/2026/11/13/openai-disbands-robotics-team-as-its-general-models-start-running-robots/
実機評価報告：https://openai.robocurve.org/stationerybench/

## 変更履歴

- 2026-12-22: 初回登録
