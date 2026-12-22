---
name: "nvdiffrec"
genre: "other"
url: "https://github.com/NVlabs/nvdiffrec"
repo: "NVlabs/nvdiffrec"
license: "unknown"
stars: 2306
forks: 254
open_issues: 72
size_kb: 133192
language: "Python"
created: "2021-11-24"
updated: "2026-08-12"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134325388364890259"]
fetched_at: "2026-12-21T17:55:59.540877+00:00"
---

# nvdiffrec

## 出来ること

- 複数視点の画像観測から、トポロジー、マテリアル、ライティングを共同最適化する研究実装。READMEは論文「Extracting Triangular 3D Models, Materials, and Lighting From Images」に記載された手法として説明している。

## 目的・背景

- 画像観測から三角形3Dモデル、マテリアル、ライティングを抽出する手法の実装。READMEにはCVPR 2022の論文情報と引用情報が掲載されている。

## 依存関係

- README記載の要件はPython 3.6以上、Visual Studio 2019以上、CUDA 11.3以上、PyTorch 1.10以上。テスト環境はAnaconda3、Python 3.9、PyTorch 1.10。Windowsセットアップ例ではCUDA Toolkit、CUDA対応PyTorch、ninja、imageio、PyOpenGL、glfw、xatlas、gdown、nvdiffrast、tiny-cuda-nnを導入する。

## 実行条件

- READMEは大容量メモリを備えたハイエンドNVIDIA GPU向けに設計したと説明し、中位クラスのGPUではJSON設定のバッチサイズを下げるよう案内している。学習進捗の表示はWindowsのみ対応。マルチGPU例はLinuxのみで実験的とされ、論文の結果は単一GPUで生成された。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows例では、Python 3.9環境を作成して有効化し、CUDAに対応するPyTorchと記載の依存パッケージをインストールする。実行例は `python train.py --config configs/bob.json`。結果は `out` フォルダーに保存される。

## 変更履歴

- 2026-12-22: 初回登録
