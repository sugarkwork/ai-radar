---
name: "PhysGaussian"
genre: "3d-motion"
url: "https://github.com/XPandora/PhysGaussian"
repo: "XPandora/PhysGaussian"
license: "unknown"
stars: 1453
language: "Python"
created: "2023-11-13"
updated: "2026-01-21"
forks: 74
open_issues: 33
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 265676
archived: false
flags: ["unverified"]
risk_notes: "READMEの実行例に記載された出力は作者の説明であり、独立した実機検証は未実施。READMEはライセンスを明記していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134242357398618308"]
fetched_at: "2026-12-21T22:54:04.874102+00:00"
---

# PhysGaussian

## 出来ること

- PhysGaussianは、3D Gaussianを物理シミュレーションと描画の共通表現として使い、変形や応力を伴う動きを生成する手法・実装。READMEでは弾性体、塑性金属、非ニュートン流体、粒状材料などを扱うと説明している。これらは作者の記述で、独立した性能評価ではない。

## 目的・背景

- READMEによると、カスタマイズしたMaterial Point Method（MPM）で3D Gaussianカーネルに運動学的変形と機械的応力を持たせ、物理シミュレーションと視覚的レンダリングに同じGaussian表現を用いる。三角形・四面体メッシュなどへの変換を必要としない設計としている。

## 依存関係

- README記載の環境構築はPython 3.9のconda環境、requirements.txt、gaussian-splatting配下のdiff-gaussian-rasterizationとsimple-knnのインストールを含む。既定のPyTorchは2.0.0+cu118。

## 実行条件

- READMEはGaussian Splattingで再構成した3Dシーンとシーン別JSON設定を入力として示す。設定には前処理、材質、材料定数、重力、時間刻み、MPMグリッド、境界条件、出力フレーム数などを指定する。サンプルモデルを使う場合はgdownで取得する手順も記載されている。READMEに記載された条件以外のハードウェア要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：`git clone --recurse-submodules git@github.com:XPandora/PhysGaussian.git`で取得し、`conda create -n PhysGaussian python=3.9`、`conda activate PhysGaussian`、`pip install -r requirements.txt`、続けてdiff-gaussian-rasterizationとsimple-knnを`pip install -e`で導入する。サンプル実行は`pip install gdown`、`bash download_sample_model.sh`の後、`python gs_simulation.py --model_path ./model/ficus_whitebg-trained/ --output_path output --config ./config/ficus_config.json --render_img --compile_video --white_bg`。READMEは画像と動画がoutput_pathに保存されると説明する。

## 変更履歴

- 2026-12-22: 初回登録
