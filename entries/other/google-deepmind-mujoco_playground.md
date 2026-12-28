---
name: "MuJoCo Playground"
genre: "other"
url: "https://github.com/google-deepmind/mujoco_playground"
repo: "google-deepmind/mujoco_playground"
license: "Apache-2.0"
stars: 2451
language: "Python"
created: "2024-12-03"
updated: "2026-12-23"
forks: 408
open_issues: 53
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 23380
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2137285248333557829"]
fetched_at: "2026-12-28T09:48:54.135770+00:00"
---

# MuJoCo Playground

## 出来ること

- MuJoCo Playgroundはロボット環境、強化学習タスク、ハードウェア連携のワークフローを提供する。READMEにはSO-101のPPO学習とポリシー再生、実機へのポリシー展開、エージェント経由でのシミュレーション・実機操作例が掲載されている。

## 目的・背景

- MuJoCoチームが開発し、reaf-sim、MuJoCo、MuJoCo Warp上に構築されたロボット向け環境群。シミュレーションと実機をまたぐワークフローを扱う。

## 依存関係

- README記載の導入手順ではuvとPython 3.12〜3.15を使用し、PyPIからplaygroundを導入する。強化学習例はplayground[rl]とRSL-RLを使用。LinuxでCUDA 12を使う場合はWarpとPyTorchのCUDA 12用インデックス指定例もある。

## 実行条件

- READMEにはCPUでの実行例、macOSまたはLinux向けのローカル開発手順、CUDA 12・CUDA 13向けの学習例がある。Quickstart Colabはローカルインストール不要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCPU例では、`uv venv --python 3.14`で仮想環境を作成・有効化し、`uv pip install --default-index https://pypi.org/simple "playground>=1.1"`で導入する。SO101PickCubeの学習例は`playground[rl]>=1.1`の`train rsl_rl`に`--env=SO101PickCube`とログ保存先を指定する。実機展開例では学習済みチェックポイントを指定して`deploy so101_pick_cube --mode=real`を実行する。手順の実機動作は独立確認していない。

## 変更履歴

- 2026-12-28: 初回登録
