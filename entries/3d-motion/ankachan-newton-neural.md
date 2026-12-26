---
name: "newton-neural"
genre: "3d-motion"
url: "https://github.com/AnkaChan/newton-neural"
flags: ["unverified"]
risk_notes: "投稿にある「110K parameters」「NeDO solver」「新しい学習済み重み」「剛体シミュレーションの改善・バグ修正」は、確認できたREADMEでは裏付けられない。READMEに記載されたモデル群はFlashNeRDで、投稿の個別主張は未確認。"
repo: "AnkaChan/newton-neural"
stars: 43
forks: 7
open_issues: 2
size_kb: 19354
language: "unknown"
created: "2026-12-01"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 29
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AnkaHeChen/status/2132737385482027272"]
fetched_at: "2026-12-26T11:00:19.430376+00:00"
---

# newton-neural

## 出来ること

- Newtonの参照ソルバーから軌跡を記録し、PyTorchでロボット力学モデルを学習・評価して、Newtonのソルバーとして利用する。READMEではFlashNeRDを収録モデルとして説明している。

## 目的・背景

- 並列ロボット環境での物理ステップが強化学習のボトルネックになる状況を対象に、学習済み力学モデルでステップを高速化することを目指す。速度がプレビューの中心で、微分可能なロールアウトと実データによる微調整機能は未収録とREADMEに記載。

## 依存関係

- README記載の要件はNewton 1.8.0以上（sim extra付き）、Warp 1.17以上、PyTorch 2.11以上、NumPy 2以上。uvを使う。

## 実行条件

- Linux（x86_64またはaarch64）、Python 3.11以上。テストと小規模実行ではGPUは任意。モデルは記録時のロボット形状、駆動特性、frame_dtに依存し、学習データで覆われた状態・制御・接触の分布外では予測の信頼性が限られるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、Newtonのcartpoleシーンを構築し、MuJoCo Warpで軌跡を記録、TrajectoryWindowsで学習用フレーム窓を作り、FlashNeRDを学習してSolverNeRDとして利用する流れを示している。

## 変更履歴

- 2026-12-26: 初回登録
