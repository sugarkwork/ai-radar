---
name: "Stable Fast 3D"
genre: "3d-motion"
url: "https://github.com/Stability-AI/stable-fast-3d"
repo: "Stability-AI/stable-fast-3d"
license: "unknown"
stars: 1983
language: "Python"
created: "2024-07-17"
updated: "2025-01-22"
forks: 242
open_issues: 50
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24886
archived: false
flags: ["unverified"]
risk_notes: "公式READMEはWindowsおよびMPS対応を実験的としており、Linuxと同等の性能・品質を保証していない。モデル利用にはHugging Faceでのアクセス申請と認証が必要。README記載の手順は実機で未検証。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:35:16.178746+00:00"
---

# Stable Fast 3D

## 出来ること

- 公式READMEによると、Stable Fast 3Dは単一画像から3Dメッシュを再構成し、UV展開されたテクスチャを含むGLBを出力する。テクスチャ解像度やリメッシュ方法（None、Triangle、Quad）を指定できる。投稿者は13個のGitHubプロジェクトを組み合わせてゲームキャラクターを動かす構想を述べているが、このリポジトリのREADMEが説明するのは画像からのメッシュ再構成であり、リギングやアニメーションではない。

## 目的・背景

- 公式READMEは、TripoSRを基盤に、アーティファクトの少ないメッシュ、UV展開されたテクスチャ、マテリアルパラメーターの予測などを導入し、ゲームへの統合を容易にすることを目的として説明している。これらはREADMEに記載された開発者側の説明で、独立した品質評価ではない。

## 依存関係

- README記載の要件はPython 3.8以上、プラットフォームに合ったPyTorch、setuptools 69.5.1、wheel、requirements.txtの依存パッケージ。Gradioデモにはrequirements-demo.txtも必要。CUDAまたはMPSは任意。モデルはHugging Faceでアクセス申請し、read権限のトークンでログインする必要がある。

## 実行条件

- READMEはCUDAまたはMPSを任意要件として挙げ、GPUが検出されない場合はCPUを自動使用すると説明している。WindowsはVisual Studio 2022が必要で実験的対応。MacのMPSも実験的で、OpenMP runtimeとPYTORCH_ENABLE_MPS_FALLBACK=1が必要。README記載では、単一画像の既定設定で約6GBのVRAMを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動推論例: `python run.py demo_files/examples/chair1.png --output-dir output/`。再構成した3Dモデルをoutput/にGLBとして保存する。実行前にREADME記載の環境・依存関係を整え、Hugging Faceのモデルアクセス申請とログインを行う。コマンドは実機で未検証。

## 変更履歴

- 2026-12-07: 初回登録
