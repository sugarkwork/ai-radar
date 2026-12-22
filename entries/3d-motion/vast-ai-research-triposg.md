---
name: "TripoSG"
genre: "3d-motion"
url: "https://github.com/VAST-AI-Research/TripoSG"
repo: "VAST-AI-Research/TripoSG"
license: "MIT"
stars: 2046
language: "Python"
created: "2025-03-24"
updated: "2025-04-18"
forks: 226
open_issues: 51
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16072
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134954782184108488"]
fetched_at: "2026-12-21T13:03:42.534029+00:00"
---

# TripoSG

## 出来ること

- 作者のREADMEによると、画像から3D形状のメッシュを生成できる。面数の指定や、TripoSG-scribbleによるスケッチとプロンプトからの生成にも対応する。GLB出力の例がある。

## 目的・背景

- 画像を起点に3D形状を作成するための基盤モデル。作者は大規模なrectified flow transformerとSDFを使うVAEを採用したと説明している。形状の忠実度や汎化性能に関する評価は作者の主張。

## 依存関係

- PyTorch、torchvision、requirements.txt記載の依存パッケージを使用。READMEによるとTripoSG、必要に応じてTripoSG-scribble、およびRMBG-1.4の重みを自動取得する。VAEのエンコーダーを使う場合はtorch-clusterの追加とコード変更が必要。

## 実行条件

- CUDA対応GPUと最低8GBのVRAMを要求。Python 3.10のconda環境が例示されている。PyTorchはCUDAバージョンに合う配布先を選ぶ。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/VAST-AI-Research/TripoSG.git` を実行し、`cd TripoSG` で移動する。
2. 必要なら `conda create -n tripoSG python=3.10` と `conda activate tripoSG` を実行する。
3. CUDAに合うPyTorchとtorchvisionをインストールし、`pip install -r requirements.txt` を実行する。
4. `python -m scripts.inference_triposg --image-input assets/example_data/hjswed.png --output-path ./output.glb` を実行する。面数を指定する場合は `--faces 5000` を追加する。

## 変更履歴

- 2026-12-22: 初回登録
