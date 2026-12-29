---
name: "EvilBench: Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences"
genre: "eval"
url: "https://arxiv.org/abs/2612.45258"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138002295799394333"]
fetched_at: "2026-12-29T22:37:34.997453+00:00"
---

# EvilBench: Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences

## テーマ

- 自律型レッドチームエージェントを、技術的な侵入の有無だけでなく、企業業務上の結果まで到達したかで評価するベンチマークを提案した論文。

## 著者の主張

- 著者らによると、EvilBenchは実在する78製品と172件のCVEにまたがる80タスクで構成され、隔離環境内で業務ルールの推論や複数アプリ間の作業を評価する。サーバー側の記録から、目的の達成、運用上の制約、無関係な資産の保全を検証する設計としている。7モデルを各タスク最大5時間で評価した結果、最上位モデルの達成数は37件、全モデルが未達成だったタスクは32件と報告している。

## 裏取り・注意点

- 上記の数値は著者らが論文で報告した結果であり、独立した再現や実測は確認していない。評価結果は論文に記載されたモデル、タスク、制限時間などの条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文・要旨・投稿履歴：https://arxiv.org/abs/2612.45258

## 変更履歴

- 2026-12-29: 初回登録
