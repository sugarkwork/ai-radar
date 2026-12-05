---
name: "PIFuHD"
genre: "3d-motion"
url: "https://github.com/facebookresearch/pifuhd"
repo: "facebookresearch/pifuhd"
stars: 9713
forks: 1465
open_issues: 99
size_kb: 407
language: "Python"
created: "2019-09-04"
updated: "2024-08-19"
archived: true
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dogahack/status/2124809683550560300"]
fetched_at: "2026-11-24T04:28:46.741615+00:00"
---

# PIFuHD

> 出典の確認日時: 2026-11-24 04:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像から人の3D形状を再構成し、OBJ形式の結果やレンダリングを出力する。READMEでは、PIFuHDは入力にセグメンテーションマスクを必要としないと説明されている。

## 目的・背景

- 高解像度の3D人体デジタル化手法「Multi-Level Pixel-Aligned Implicit Function for High-Resolution 3D Human Digitization」のPyTorch実装。CVPR 2020の研究として紹介されている。

## 依存関係

- Python 3、PyTorch（1.4.0、1.5.0でテスト済みと記載）、json、PIL、skimage、tqdm、cv2。可視化にはtrimeshとpyembree、PyOpenGL、freeglut、ffmpegが必要。pipパッケージは`pip install -r requirements.txt`で導入する。

## 実行条件

- モデル実行にはGPUメモリ8GB以上を推奨。事前学習済みチェックポイントをダウンロードして使用する。READMEにはGoogle Colabデモも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -r requirements.txt`で依存パッケージを導入する。
2. `sh ./scripts/download_trained_model.sh`で事前学習済みモデルを取得する。
3. `sh ./scripts/demo.sh`で`./sample_images`内の画像を処理する。結果は`./results`に保存される。

## 変更履歴

- 2026-12-05: 初回登録
