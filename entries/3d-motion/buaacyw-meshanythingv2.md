---
name: "MeshAnything V2"
genre: "3d-motion"
url: "https://github.com/buaacyw/MeshAnythingV2"
repo: "buaacyw/MeshAnythingV2"
license: "unknown"
stars: 1069
language: "Python"
created: "2024-08-05"
updated: "2025-04-28"
forks: 76
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16932
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIの取得値でunknown。READMEはUbuntu 22・CUDA 11.8・A800で環境をテストしたと記載し、A6000では生成に約8GB・45秒とするが、実用性能は入力メッシュや面数に依存する。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/0x_rody/status/2130025491423691228"]
fetched_at: "2026-12-08T13:36:47.626869+00:00"
---

# MeshAnything V2

## 出来ること

- 公式READMEはMeshAnything V2を、Artist-Created Mesh生成と隣接メッシュのトークン化を行う実装として説明する。Rodin等で得た高密度メッシュを入力する手順、OBJメッシュまたは法線付き点群から推論するCLI例、ローカルGradioデモを記載。入力は単位バウンディングボックスに正規化され、入力メッシュの上方向は+Yが推奨される。READMEによれば学習対象は1600面未満で、1600面を超えるメッシュは生成できない。

## 目的・背景

- 計算資源の制約から、少ない面数で形状を表現するメッシュ生成を目的としているとREADMEは説明する。入力形状が十分に明瞭でない場合、1600面以内で表現するのが難しいとしている。

## 依存関係

- READMEのインストール例はPython 3.10.13、PyTorch 2.1.1、torchvision 0.16.1、torchaudio 2.1.1（CUDA 11.8向け）、requirements.txt、flash-attn、Gradioを指定する。学習時はtraining_requirements.txtもインストールする。

## 実行条件

- READMEではUbuntu 22、CUDA 11.8、A800で環境をテストしたとしている。推論にはOBJ等のメッシュ、または形状(N, 6)の.npy点群が使える。点群の先頭3列は座標、後ろ3列は法線。A6000での生成時間とメモリ使用量は約45秒・8GBとの記載があるが、面数に依存する作者側の説明であり、独立計測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのメッシュ推論例: `python main.py --input_path examples/wand.obj --out_dir mesh_output --input_type mesh`。Marching Cubesで前処理する例: `python main.py --input_dir examples --out_dir mesh_output --input_type mesh --mc`。点群入力は法線を含む(N, 6)の.npyを用意し、`python main.py --input_path pc_examples/grenade.npy --out_dir pc_output --input_type pc_normal`。前提環境の構築やモデル重みの準備を含む完全なセットアップはREADMEのInstallationを参照。

## 変更履歴

- 2026-12-08: 初回登録
