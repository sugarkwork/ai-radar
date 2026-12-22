---
name: "openpi"
genre: "other"
url: "https://github.com/Physical-Intelligence/openpi"
flags: ["unverified"]
risk_notes: "unverified。実機での実用性・再現性は未確認。作者は独自ロボットへの適用が成功するとは限らないと明記。添付READMEは推論コードの途中で終了しており、完全な推論手順は確認できない。"
repo: "Physical-Intelligence/openpi"
stars: 15065
forks: 2718
open_issues: 397
size_kb: 25309
language: "Python"
created: "2024-10-21"
updated: "2026-08-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:02:21.097713+00:00"
---

# openpi

## 出来ること

- π₀、π₀-FAST、π₀.₅のベースモデルと、DROID・ALOHA・LIBEROなど向けの調整済みチェックポイントを提供。推論や独自データでの追加学習に利用できると作者は説明している。π₀.₅の学習・推論はflow matching headのみ対応。

## 目的・背景

- 画像と言語をロボットの動作に結び付けるVision-Language-Actionモデルの研究・適用を目的とする。作者によるとベースモデルは1万時間超のロボットデータで事前学習されている。異なるロボットへの汎化は保証されない。

## 依存関係

- Python環境の管理にuvを使用。LeRobotの取得にはGIT_LFS_SKIP_SMUDGE=1を指定する。Gitサブモジュールを使用。Dockerによる導入手順も案内されている。

## 実行条件

- READMEではUbuntu 22.04でテスト済み、他OSは非対応。NVIDIA GPUのメモリ目安は推論8 GB超、LoRA追加学習22.5 GB超、全量追加学習70 GB超。複数GPUのモデル並列はfsdp_devicesで設定可能。複数ノード学習は未対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ubuntu 22.04と対応GPUを用意し、uvを導入する。git clone --recurse-submodules git@github.com:Physical-Intelligence/openpi.git で取得し、リポジトリ内で GIT_LFS_SKIP_SMUDGE=1 uv sync、続いて GIT_LFS_SKIP_SMUDGE=1 uv pip install -e . を実行する。READMEの推論例ではpi05_droid設定とgs://openpi-assets/checkpoints/pi05_droidを指定してチェックポイントを取得する。

## 変更履歴

- 2026-12-22: 初回登録
