---
name: "CosyPose"
genre: "3d-motion"
url: "https://github.com/yannlabb/cosypose"
flags: ["unverified"]
risk_notes: "READMEは保守終了を明記。導入例のclone先は ylabbe/cosypose で、登録対象URLと表記が異なる。対象版との一致は不明。"
repo: "yannlabb/cosypose"
stars: 352
forks: 96
open_issues: 32
size_kb: 47481
language: "Python"
created: "2020-08-18"
updated: "2022-09-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/cutetoxicguy/status/2134740369564922203"]
fetched_at: "2026-12-20T21:12:53.012851+00:00"
---

# CosyPose

## 出来ること

- RGB画像と既知の3Dモデルを使い、物体の位置と回転を推定する。複数視点の物体候補を対応付け、シーン全体を調整するコードを提供。

## 目的・背景

- 単一視点での遮蔽や検出・姿勢推定の誤りを、複数カメラの情報で補うことを目的とする。

## 依存関係

- READMEではPyTorch、Conda、Git LFS、pybulletを使用。評価用にbop_toolkitの独自forkを利用する。

## 実行条件

- 既知の3D物体モデルが必要。単一視点推定にはRGB画像と2D境界ボックスを使用。学習コードは複数GPU・複数ノードでの並列化に対応するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順ではサブモジュールを含めてcloneし、リポジトリ内で `conda env create -n cosypose --file environment.yaml`、`conda activate cosypose`、`git lfs pull`、`python setup.py install` を順に実行する。clone先の表記差に注意。

## 変更履歴

- 2026-12-20: 初回登録
