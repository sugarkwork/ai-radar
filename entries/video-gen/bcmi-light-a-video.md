---
name: "Light-A-Video"
genre: "video-gen"
url: "https://github.com/bcmi/Light-A-Video"
repo: "bcmi/Light-A-Video"
license: "Apache-2.0"
stars: 544
language: "Python"
created: "2025-01-16"
updated: "2026-11-25"
forks: 35
open_issues: 17
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 27515
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/dextune/status/2126579346391326792"]
fetched_at: "2027-01-02T08:20:34.143720+00:00"
---

# Light-A-Video

## 出来ること

- 画像リライティングモデルと動画拡散モデルのモーション事前情報を組み合わせ、動画または前景シーケンスの照明を制御する学習不要の手法。READMEは、フレーム間の照明源を安定させるConsistent Light Attention（CLA）と、元動画とリライティング結果を線形ブレンドして時間方向の見た目の遷移を滑らかにするProgressive Light Fusion（PLF）を説明している。Wan2.1およびCogVideoXバックボーンにも対応すると記載されている。

## 目的・背景

- READMEによると、画像リライティングをフレームごとに適用すると照明源やリライティング後の見た目が一貫せず、ちらつきが生じる課題に対し、フレーム間の相互作用と段階的なブレンドで時間的一貫性を目指す。改善効果はREADME内で著者らが述べている実験結果であり、ここでは独立に検証していない。

## 依存関係

- READMEの基本手順はPython 3.10のconda環境とrequirements.txtを使用する。事前学習モデルとしてIC-Light、SD RealisticVision、Animatediff Motion-Adapter-V-1.5.3を挙げ、自動ダウンロードと説明している。前景抽出手順にはSAM2を使用。Wan2.1手順ではDiffusersをソースからインストールし、Wan2.1-T2V-1.3B-Diffusersを使用する。CogVideoX手順ではTHUDM/CogVideoX-2bを使用する。

## 実行条件

- README記載の基本実行例は `python lav_relight.py --config "configs/relight/car.yaml"`。前景シーケンスの抽出と背景生成を行う例は `python sam2.py --video_name car --x 255 --y 255` に続けて `python lav_paint.py --config "configs/relight_inpaint/car.yaml"`。READMEには必要なGPU、VRAM、OSの明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをcloneし、`conda create -n lav python=3.10`、`conda activate lav`、`pip install -r requirements.txt` を実行する。続けて `python lav_relight.py --config "configs/relight/car.yaml"` を実行する。READMEはHugging Face SpacesのGradioデモも案内している。

## 変更履歴

- 2027-01-02: 初回登録
