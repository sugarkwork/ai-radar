---
name: "GenSfM"
genre: "3d-motion"
url: "https://github.com/dotb1ue/GenSfm"
repo: "dotb1ue/GenSfm"
license: "MIT"
stars: 79
forks: 3
open_issues: 1
size_kb: 99545
language: "Python"
created: "2026-10-23"
updated: "2026-11-05"
archived: false
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2125295890164514874"]
fetched_at: "2026-12-28T06:35:14.749254+00:00"
---

# GenSfM

## 出来ること

- 同一物体を写した少数の未キャリブレーション画像から、3D形状、外観、カメラ姿勢をまとめて推定します。READMEでは、メッシュ、3D Gaussians、予測カメラを出力すると説明しています。

## 目的・背景

- READMEによると、ネイティブな3D diffusionで形状と視点ごとの姿勢潜在表現を生成し、推定カメラを使う第2段階で形状とテクスチャを復元します。これはREADMEに記載された方式・機能の説明で、ここでは独立した性能検証を示していません。

## 依存関係

- READMEの既定環境はPython 3.12、PyTorch 2.9.1、CUDA 12.8です。Linux、NVIDIA GPU、CUDA toolkit（nvcc）が必要と記載されています。初回実行時には事前学習済みモデル（約5.8 GB）とTorch Hub経由のDINOv2画像エンコーダーを取得します。

## 実行条件

- README記載のクイックスタートはLinux、NVIDIA GPU、CUDA toolkitを前提とします。入力は同じ剛体物体の2〜4視点で、異なる側を覆う4視点を推奨。前景マスク付きRGBA画像を使い、RGB写真では`--remove-background`でマスク生成もできます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをサブモジュール込みでcloneし、`. ./setup.sh --new-env --basic --spconv --mipgaussian --nvdiffrast`を実行して`gensfm`環境を有効化します。`ATTN_BACKEND=sdpa`、`ATTN_BACKEND_WITH_ATTN_BIAS=sdpa`、`SPCONV_ALGO=native`を設定後、`python example_multi_image.py --input-dir assets/example/wagon --pretrained dotblue/GenSfm --output-dir outputs/wagon`を実行します。自分の画像は`--images`で指定でき、READMEには入力例と出力ファイルの説明があります。

## 変更履歴

- 2026-12-28: 初回登録
