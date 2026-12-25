---
name: "Portfolio Optimization Powered by NVIDIA cuOpt"
genre: "finance-quant"
url: "https://github.com/NVIDIA-AI-Blueprints/portfolio-optimization"
flags: ["unverified"]
risk_notes: "READMEの最大160倍・100倍という高速化は作者の報告であり、提示資料では比較条件や独立した測定結果を確認できない。投資収益の実績や実取引機能は確認できない。推奨ハードウェア構成は大規模処理向けで、最低動作要件は不明。"
repo: "NVIDIA-AI-Blueprints/portfolio-optimization"
stars: 522
forks: 128
open_issues: 7
size_kb: 26015
language: "Jupyter Notebook"
created: "2025-10-27"
updated: "2026-12-15"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:34:30.021775+00:00"
---

# Portfolio Optimization Powered by NVIDIA cuOpt

## 出来ること

- NVIDIA cuOptによるMean-CVaRポートフォリオ最適化、RAPIDS cuMLによるGPU上のKDEシナリオ生成、リバランス戦略のバックテストを学べる。効率的フロンティアのノートブックとStreamlitデモも案内されている。

## 目的・背景

- 市場データからシナリオ生成、リスクを考慮した最適化、戦略評価までをつなぐ開発者向けの実装例。作者はGPUによる反復的な最適化を目的としている。実取引の発注機能や収益改善は確認できない。

## 依存関係

- NVIDIA cuOpt、RAPIDS cuML、CUDA、uv、Notebook利用時のJupyter関連パッケージ。READMEはNVIDIA PyTorchコンテナを案内している。cuda12、cuda13、cuda13-socpは排他的な選択肢。cuda13-socpはcuOptのみで、GPU KDE/CVaRリバランス用ではない。追加ソフトウェアのライセンス確認が必要。

## 実行条件

- READMEの大規模処理向け推奨構成はx86-64またはARM64、H100 SXM（compute capability 9.0）以上、32コア以上、RAM 64GB以上、空きNVMe SSD 100GB以上、CUDA 13.0、ドライバー580.65.06以上。Linuxはglibc 2.28以上。CUDA 12向けの依存構成も記載されている。Jupyterは8888、Streamlitは8501のポートを使用する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いGPU対応のNVIDIA PyTorchコンテナを起動し、リポジトリをcloneする。uvを導入し、CUDA 13環境では `uv sync --extra cuda13 --group notebooks` を実行する。CUDA 12では `--extra cuda12` を選ぶ。`uv run python -m ipykernel install --user --name=portfolio-opt --display-name "Portfolio Optimization"` でカーネルを登録し、`uv run jupyter lab` を起動する。notebooks/cvar_basic.ipynbを開き、Portfolio Optimizationカーネルを選択する。

## 変更履歴

- 2026-12-25: 初回登録
