---
name: "SyncMVD"
genre: "3d-motion"
url: "https://github.com/LIU-Yuxin/SyncMVD"
repo: "LIU-Yuxin/SyncMVD"
flags: ["unverified"]
risk_notes: "Linux・NVIDIA GPUで開発・テストしたと作者が説明。Windowsでは互換性問題があり得る。GLB読み込みは不安定な可能性がある。必要GPUメモリ量はREADMEに記載なし。"
stars: 183
forks: 12
open_issues: 13
size_kb: 64789
language: "Python"
created: "2023-12-09"
updated: "2025-03-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134785923485516099"]
fetched_at: "2026-12-21T07:33:50.060964+00:00"
---

# SyncMVD

## 出来ること

- 既存の3Dメッシュとテキストプロンプトからテクスチャを生成する。作者によると、各ノイズ除去ステップで複数視点の生成内容を共有し、継ぎ目や断片化の抑制を図る。

## 目的・背景

- 視点ごとの生成内容の不一致を抑え、3D表面のテクスチャに一貫性を持たせる。論文は Text-Guided Texturing by Synchronized Multi-View Diffusion。

## 依存関係

- PyTorch、Diffusers、PyTorch3Dを使用。READMEではPython 3.8のConda環境を例示。PyTorch3Dの配布バイナリはPython・CUDA・PyTorchの版に合わせて選ぶ。事前学習済みStable Diffusion v1.5とControlNetモデルは必要時に自動取得される。

## 実行条件

- 作者のテスト環境はLinuxとNVIDIA GPU。入力はUVを持つOBJ、MTL、関連テクスチャ。XAtlasによる自動UV展開も利用可能。GLBは実験的対応。反転した面法線や重複UVを避け、三角形数は約4万以内を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/LIU-Yuxin/SyncMVD.git` を実行し、`cd SyncMVD`。
2. `conda create -n syncmvd python=3.8`、`conda activate syncmvd`、`pip install -r requirements.txt` を実行。
3. 環境に合うPyTorch3DをREADMEの手順で導入。
4. `data/face/config.yaml` などの設定例を参考に入力と設定を用意。
5. `python run_experiment.py --config data/face/config.yaml` を実行。出力先未指定時は設定ファイルと同じフォルダに保存される。

## 変更履歴

- 2026-12-22: 初回登録
