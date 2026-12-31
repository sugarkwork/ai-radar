---
name: "MatGL (Materials Graph Library)"
genre: "other"
url: "https://github.com/materialyzeai/matgl"
repo: "materialyzeai/matgl"
license: "BSD-3-Clause"
stars: 584
language: "Python"
created: "2022-08-29"
updated: "2026-12-23"
forks: 121
open_issues: 2
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 52
size_kb: 223157
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・適用範囲はプロジェクト側の説明であり、独立した実測として確認したものではありません。v3.0.0ではDGLサポートが削除され、PyTorch Geometricのみが対象です。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138365255017439453"]
fetched_at: "2026-12-31T18:48:18.681965+00:00"
---

# MatGL (Materials Graph Library)

## 出来ること

- 原子をグラフで表現し、材料特性の予測や機械学習原子間ポテンシャルの開発に使うグラフ深層学習ライブラリ。READMEではM3GNet、MEGNet、TensorNet、SO3Net、CHGNet、QETを紹介しています。

## 目的・背景

- 材料科学向けのグラフ深層学習モデルを開発・共有するための拡張可能な基盤として説明されています。

## 依存関係

- READMEの標準導入手順は `pip install matgl`。任意の高速化バックエンドとして `matgl[ops]`（NVIDIA GPU向けNVIDIA Warp kernels）と `matgl[jax]`（CPU、CUDA、Apple Silicon向けJAX/XLA推論）が記載されています。

## 実行条件

- READMEには、標準導入の詳細なOS・Pythonバージョン要件は示されていません。任意バックエンドの記載上、opsはNVIDIA GPU、jaxはCPU・CUDA・Apple Siliconが対象です。v3.0.0以降はPyTorch Geometricを対象とし、DGLサポートは削除されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本導入コマンドは `pip install matgl` です。高速化バックエンドが必要な場合は、環境に応じて `pip install matgl[ops]` または `pip install matgl[jax]` を選びます。

## 変更履歴

- 2026-12-31: 初回登録
