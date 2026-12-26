---
name: "DrapeNet: Garment Generation and Self-Supervised Draping"
genre: "3d-motion"
url: "https://github.com/liren2515/DrapeNet"
repo: "liren2515/DrapeNet"
license: "GPL-3.0"
stars: 128
language: "Python"
created: "2023-03-20"
updated: "2023-09-06"
forks: 11
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 124636
archived: false
flags: ["unverified"]
risk_notes: "README記載の環境・手順に基づく紹介です。実機での動作や再現性は未確認です。SMPLモデルは別途取得して配置する必要があり、データセットの取得先もREADMEで案内されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136771509192417558"]
fetched_at: "2026-12-26T21:02:19.382269+00:00"
---

# DrapeNet: Garment Generation and Self-Supervised Draping

## 出来ること

- 衣服メッシュの前処理、Encoder-Decoderの学習、コードとメッシュの出力、衣服編集、ドレーピングを行うためのコードと手順がREADMEにあります。READMEは「Garment Generation and Self-Supervised Draping」と説明しています。具体的な生成品質や効果は独立に確認していません。

## 目的・背景

- CVPR 2023論文「DrapeNet: Garment Generation and Self-Supervised Draping」の公式リポジトリです。READMEはMeshUDFを基盤として挙げています。

## 依存関係

- README記載の環境はUbuntu 20.04、Python 3.8.6、PyTorch 1.13.1（CUDA 11.7）です。セットアップ手順ではnumpy、open3d、einops、hesiod、fvcore、tensorboard、trimesh、cython、networkx、PyTorch、PyTorch3Dを扱い、meshudfのビルド・インストールも案内しています。

## 実行条件

- READMEにはvirtualenvまたはDockerでのセットアップ手順があります。Docker実行例はGPUを指定しています。SMPLモデルを別途取得し、`./smpl_pytorch` に配置する手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのEncoder-Decoder手順は、`cd encdec` の後、`python3 preprocess_udf.py </path/to/meshes> </out/path>`、`python3 train_encdec.py`、`python3 export_codes.py </path/to/run/cfg/file>`、`python3 export_meshes.py </path/to/run/cfg/file>` の順です。編集は `cd editing` の後に `create_dset.py`、`compute_weights.py`、`edit.py`、ドレーピングは `cd draping` の後に `python3 drape.py` を実行する例が示されています。

## 変更履歴

- 2026-12-26: 初回登録
