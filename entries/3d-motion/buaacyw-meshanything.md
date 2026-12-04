---
name: "MeshAnything"
genre: "3d-motion"
url: "https://github.com/buaacyw/MeshAnything"
repo: "buaacyw/MeshAnything"
license: "unknown"
stars: 2332
language: "Python"
created: "2024-06-16"
updated: "2025-04-28"
forks: 111
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 83635
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120170894530105540"]
fetched_at: "2026-11-29T23:56:03.069981+00:00"
---

# MeshAnything

## 出来ること

- 入力メッシュまたは法線付き点群からメッシュを生成する。入力メッシュは単位バウンディングボックスに正規化される。READMEでは、再構成・スキャン・SDSベース手法の出力を入力として使うことを推奨している。

## 目的・背景

- アーティストが作成したメッシュを自己回帰Transformerで生成する研究プロジェクト。READMEは、形状が十分にシャープでない場合、800面の制限では表現が難しく、結果が悪くなることがあると説明している。

## 依存関係

- README記載の環境構築ではPython 3.10.13、PyTorch 2.1.1、torchvision 0.16.1、torchaudio 2.1.1、requirements.txt、およびflash-attnを使用する。

## 実行条件

- READMEでテスト済みとされる環境はUbuntu 22、CUDA 11.8、A100/A800/A6000。A6000では生成に約7GBのメモリと約30秒を要するとREADMEに記載されている。生成可能なメッシュは800面まで。点群入力は法線を含む.npy形式で、形状は(N, 6)、座標3列と法線3列。入力メッシュの上方向は+Yが推奨される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従って依存環境を用意し、メッシュ入力なら `python main.py --input_path examples/wand.obj --out_dir mesh_output --input_type mesh`、法線付き点群なら `python main.py --input_path pc_examples/mouse.npy --out_dir pc_output --input_type pc_normal` を実行する。ローカルGradioデモは `python app.py`。

## 変更履歴

- 2026-12-04: 初回登録
