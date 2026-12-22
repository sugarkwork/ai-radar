---
name: "ACT: Action Chunking with Transformers"
genre: "3d-motion"
url: "https://github.com/tonyzhaozh/act"
repo: "tonyzhaozh/act"
stars: 2385
forks: 442
open_issues: 39
size_kb: 11194
language: "Python"
created: "2023-02-22"
updated: "2024-07-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134939431257907383"]
fetched_at: "2026-12-21T13:28:45.274860+00:00"
---

# ACT: Action Chunking with Transformers

## 出来ること

- ACTを学習・評価できる。Transfer CubeとBimanual Insertionのシミュレーション環境を収録。実機利用にはALOHAの追加インストールが必要。

## 目的・背景

- Transformerを用いたAction Chunkingによるロボット方策の模倣学習実装。関節空間とエンドエフェクタ空間のシミュレーション環境を提供する。

## 依存関係

- READMEの導入手順ではtorch、torchvision、pyquaternion、pyyaml、rospkg、pexpect、mujoco==2.3.7、dm_control==1.0.14、opencv-python、matplotlib、einops、packaging、h5py、ipythonを使用する。detrも編集可能モードでインストールする。

## 実行条件

- READMEはConda環境でPython 3.8.10を指定する。実機には別途ALOHAが必要。対応OSはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従って依存関係を導入し、リポジトリ直下で以下を実行する。保存先は置き換える。
```bash
python3 record_sim_episodes.py --task_name sim_transfer_cube_scripted --dataset_dir <data_dir> --num_episodes 50
python3 imitate_episodes.py --task_name sim_transfer_cube_scripted --ckpt_dir <ckpt_dir> --policy_class ACT --kl_weight 10 --chunk_size 100 --hidden_dim 512 --batch_size 8 --dim_feedforward 3200 --num_epochs 2000 --lr 1e-5 --seed 0
```
評価には学習コマンドに `--eval` を追加する。

## 変更履歴

- 2026-12-22: 初回登録
