---
name: "GraG — Grasp in Gaussians"
genre: "3d-motion"
url: "https://github.com/aidilayce/GraG"
repo: "aidilayce/GraG"
license: "MIT"
stars: 30
language: "Python"
created: "2026-04-09"
updated: "2026-10-12"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 21842
archived: false
flags: ["unverified"]
risk_notes: "作者はRTX 4090で100フレーム約16分と報告。独立した速度・精度の検証値は未確認。論文の接触判定にはGeminiを使用。各外部モデルには個別のライセンスがある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134816132196401474"]
fetched_at: "2026-12-21T07:28:13.905090+00:00"
---

# GraG — Grasp in Gaussians

## 出来ること

- 単眼動画から手の姿勢と操作対象物体の軌跡を推定する。カメラ座標系の軌跡、物体の標準形状メッシュ、再構成を重ねた動画を出力する。

## 目的・背景

- SIGGRAPH Asia 2026の研究実装。物体を少数のキーフレームから再構成し、Dyn-HaMRで初期化した手とともにSum-of-Gaussiansの目的関数で追跡する。接触フラグにはGeminiまたは手と物体のマスクの近接度を使う。

## 依存関係

- Python 3.12、CUDA 12.1、PyTorch 2.4.1、uv。PyTorch3D、gsplat、nvdiffrast、chumpy、kaolinのビルドが必要。SAM 3D Objects、Dyn-HaMR、MANOのチェックポイント等を配置する。SAM 3、Depth Anything 3、GLM-4.1Vは初回利用時にHugging Faceから取得する。

## 実行条件

- READMEでは24 GB GPU 1台で動作すると説明。SAM 3のアクセス申請とHugging Faceへのログインが必要。GEMINI_API_KEYはGeminiによる接触判定を使う場合に設定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、uv venv --python 3.12 .venv、source .venv/bin/activate、uv sync --extra evalを実行。INSTALL.mdに従いCUDA拡張をビルドし、README指定のモデルを配置する。bash recon.sh path/to/video.mp4 を実行。結果は outputs/<video>/<timestamp>/ に保存される。

## 変更履歴

- 2026-12-22: 初回登録
