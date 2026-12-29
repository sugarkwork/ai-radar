---
name: "Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents"
genre: "article"
url: "https://arxiv.org/abs/2612.41960"
published: "2026-12-25"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2137996717433774550"]
fetched_at: "2026-12-29T22:47:47.291014+00:00"
---

# Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents

## テーマ

- 階層型VLAロボットにおいて、遅い視覚言語プランナーの計画待ちを減らすため、計画の先読みと、採用時の現在画像に基づくサブゴールの座標更新を組み合わせる研究。

## 著者の主張

- 著者らは、プランナーやVLAを再学習せずに計画を事前要求し、先読みの精度、残り時間、遅延から先読み範囲を選ぶスケジューラーを提案している。遅延を注入した操作ベンチマークの閉ループシミュレーションでは、学習済み構成要素を使った17.6秒の推論プランナーで期限内成功率が2.9%から9.7%になったと報告している。

## 裏取り・注意点

- 上記の数値は論文著者によるシミュレーション結果であり、独立実測ではない。著者らは1.4秒のローカルプランナーでは統計的に有意な改善が観察されず、全構成要素を学習済みモデルにした場合の絶対成功率も低いと述べている。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文一次資料: https://arxiv.org/abs/2612.41960

## 変更履歴

- 2026-12-29: 初回登録
