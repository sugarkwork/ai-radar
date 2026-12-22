---
name: "MatSpray"
genre: "other"
url: "https://github.com/cgtuebingen/MatSpray"
repo: "cgtuebingen/MatSpray"
stars: 60
forks: 3
open_issues: 2
size_kb: 51796
language: "Python"
created: "2025-12-18"
updated: "2026-03-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134272550591254638"]
fetched_at: "2026-12-21T20:43:40.761386+00:00"
---

# MatSpray

## 出来ること

- 拡散モデルによる視点ごとの材料推定を3D Gaussian表現へ統合し、再照明可能な3Dアセットを作るフレームワーク。READMEではbase color、roughness、metallicの推定と、Gaussian ray tracing、Neural Mergerによる統合・調整を説明している。

## 目的・背景

- 2D拡散モデルが持つ材料に関する知識を3D Gaussian Splattingの形状へ融合し、物理ベースの材料を持つ再照明可能なアセットを得ることを目的とする。性能や再現性の独立検証はこの登録では行っていない。

## 依存関係

- README記載の主な依存はPyTorch（CUDA 11.8対応の導入例）、CUDA拡張群、OptiX SDK 7.4.0、Slang 2025.2.2、nanobind、scikit-build-core。工程に応じてBlender、COLMAP、RGB2X、DiffusionRendererなども案内されている。

## 実行条件

- READMEはUbuntu 20.04以降（Ubuntu 22.04でテスト）、NVIDIA GPU compute capability 7.0以上、NVIDIA Driver 525以上、CUDA Toolkit 11.8、Python 3.10、CMake 3.26以上、GCC/G++ 11または12を記載。RAM 32 GB以上と空きディスク約50 GBを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのInstallationに従い、リポジトリを取得してPython venvを作成し、CUDA 11.8対応PyTorchとrequirements.txtの依存を導入する。続いてCUDA拡張をビルドし、OptiX SDK・Slang・nanobind関連を設定してOptiXレンダラーをビルドする。データ準備やパイプライン実行の具体的な引数はREADMEの該当手順を参照。

## 変更履歴

- 2026-12-22: 初回登録
