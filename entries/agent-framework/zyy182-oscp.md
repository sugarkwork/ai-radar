---
name: "OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents"
genre: "agent-framework"
url: "https://github.com/zyy182/OSCP"
repo: "zyy182/OSCP"
license: "Apache-2.0"
stars: 20
language: "Python"
created: "2026-12-08"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1934
archived: false
flags: ["unverified"]
risk_notes: "性能値・学習効率はREADMEに記載された著者報告であり、独立実測ではない。README入力が途中で切れているため、依存関係、実行条件、最短手順の記載は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130755849706741857"]
fetched_at: "2026-12-28T08:46:21.167733+00:00"
---

# OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents

## 出来ること

- OSCPは、強化学習で学習するエージェントに補助的な予測学習を加える手法。READMEによると、成功軌跡からタスクに関係する状態変化を抽出し、時間順に並べた複数ステップの目標を、同じポリシーモデルに教師強制クロスエントロピーで学習させる。テスト時は通常のプロンプトで行動を生成すると説明されている。

## 目的・背景

- 長い観測文全体を再構成する代わりに、タスクに関係する状態変化だけを順序付きで予測させることで、エージェントのRL学習を補助する設計。READMEには、追加の環境相互作用や独立した世界モデルを必要としないと記載されている。

## 依存関係

- README入力で依存関係の節を確認できず、必要なライブラリやバージョンは不明。

## 実行条件

- README入力で実行条件の節を確認できず、必要な環境・計算資源や対応OSは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README入力で実行手順を確認できないため、再現手順は記載できない。

## 変更履歴

- 2026-12-28: 初回登録
