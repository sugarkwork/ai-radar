---
name: "ZIPP"
genre: "other"
url: "https://github.com/xth430/zipp"
repo: "xth430/zipp"
stars: 23
forks: 1
open_issues: 0
size_kb: 4860
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2136326071922700411"]
fetched_at: "2026-12-25T13:34:35.101393+00:00"
---

# ZIPP

## 出来ること

- 画像群から初期再構成を推定するか、既存の再構成を入力し、画像上の点を予測位置の近傍で対応付けてカメラ姿勢、内部パラメータ、3D点を調整する。出力はCOLMAPモデルのカメラと疎な点で、READMEによると3D Gaussian splattingのコードから直接読み込める。

## 目的・背景

- READMEでは、feed-forward方式の3D再構成をピクセル精度まで細かく調整するツールとして説明されている。ETH3Dでのpose AUCなどの数値はREADME著者による報告であり、ここでは独立に再測定していない。

## 依存関係

- README記載の主な依存・前提は、Linux、gcc、Ampere世代以降のNVIDIA GPU、NVIDIA driver 570以降（CUDA 12.8）、uvまたはpip。既定のVGGT-Ω初期化にはチェックポイントへのアクセスが必要で、Hugging Faceアカウントでアクセス申請すると記載されている。VGGTを初期化に使う方法も記載されている。

## 実行条件

- READMEはPython 3.11を使うuv手順と、Python 3.11または3.12を使うpip手順を示す。GPUメモリ24 GBを推奨し、少ない場合は`--ff-chunk 32`を使う案内がある。入力画像はサブフォルダなしの`.jpg`、`.jpeg`または`.png`。READMEの記載に基づく条件で、実機での動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、ETH3Dの11枚のサンプル画像を展開し、`zipp statue/images/dslr_images_undistorted -o statue_zipp --single-camera`を実行する。初回はチェックポイントの取得とGPUカーネルのコンパイルが行われると記載。自分の画像には`zipp images/ -o out/ --single-camera`を案内している。

## 変更履歴

- 2026-12-25: 初回登録
