---
name: "legged_gym"
genre: "other"
url: "https://github.com/leggedrobotics/legged_gym"
repo: "leggedrobotics/legged_gym"
license: "unknown"
stars: 3220
language: "Python"
created: "2021-10-18"
updated: "2025-05-29"
forks: 584
open_issues: 59
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 36960
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:14:55.707870+00:00"
---

# legged_gym

## 出来ること

- 公式READMEによると、NVIDIA Isaac Gymを使い、ANYmalなどのロボットを不整地で歩行させるための学習環境を提供します。アクチュエータネットワーク、摩擦・質量のランダム化、ノイズ付き観測、学習中のランダムな外力を含み、sim-to-real transfer向けの構成要素を備えると説明されています。これはREADMEに記載された機能説明であり、個別環境での実機性能を独立に確認した結果ではありません。

## 目的・背景

- READMEは、NVIDIAがIsaac GymからIsaac Simへ移行したことを受け、環境をIsaac Labへ移植したと説明しています。Isaac Gym版は更新とサポートが限定的になるため、新しい用途ではIsaac Labへの移行を推奨しています。

## 依存関係

- READMEの導入手順では、Python 3.6、3.7、または3.8（3.8を推奨）、PyTorch 1.10とCUDA 11.3、Isaac Gym Preview 3、rsl_rl v1.0.2を指定しています。Isaac Gym Preview 2は動作しないと記載されています。

## 実行条件

- README記載の導入方法は、Python仮想環境を作成し、PyTorchとIsaac Gymを導入してからrsl_rl v1.0.2と本リポジトリをeditable installする手順です。学習例は `python legged_gym/scripts/train.py --task=anymal_c_flat`、学習済みポリシーの再生例は `python legged_gym/scripts/play.py --task=anymal_c_flat` です。CPU実行では `--sim_device=cpu` と `--rl_device=cpu`、描画なしでは `--headless` を追加できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの順に、Python 3.8の仮想環境を作成し、README指定のPyTorch 1.10/CUDA 11.3を導入します。Isaac Gym Preview 3を入れて例のスクリプトを実行し、rsl_rlをv1.0.2に切り替えてeditable installした後、legged_gymをeditable installします。続けて `python legged_gym/scripts/train.py --task=anymal_c_flat` で学習を開始できます。環境やGPUでの実行確認は行っていません。

## 変更履歴

- 2026-12-21: 初回登録
