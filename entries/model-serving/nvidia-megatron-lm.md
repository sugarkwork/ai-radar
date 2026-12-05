---
name: "Megatron-LM / Megatron Core"
genre: "model-serving"
url: "https://github.com/NVIDIA/Megatron-LM"
repo: "NVIDIA/Megatron-LM"
license: "unknown"
stars: 18488
language: "Python"
created: "2019-03-21"
updated: "2026-11-26"
forks: 4778
open_issues: 2179
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 207762
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/crazyMLguy/status/2125747999666291168"]
fetched_at: "2026-11-26T05:27:58.267403+00:00"
---

# Megatron-LM / Megatron Core

> 出典の確認日時: 2026-11-26 05:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Megatron-LMはMegatron Coreと事前設定済み学習スクリプトを含む参照実装。Megatron Coreは、Transformer構成部品、テンソル・パイプライン・データ・エキスパート・コンテキスト並列化、FP16/BF16/FP8/FP4混合精度、モデル構成を提供する。README掲載のベンチマーク値は特定のモデル、GPU構成、精度、系列長などでの測定値で、READMEは性能が条件に依存すると説明している。

## 目的・背景

- 研究チームの実験や分散学習の学習にはMegatron-LM、独自の学習基盤を構築する開発者には組み合わせ可能なMegatron Coreを想定している。

## 依存関係

- READMEではPython 3.12以降とPyTorch 2.6.0以降を推奨している。

## 実行条件

- README記載の推奨環境はPython 3.12以降、PyTorch 2.6.0以降。ソースからのビルドはメモリを多く使うことがあり、メモリ不足時はMAX_JOBSで並列コンパイル数を制限する方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のPyPI導入手順は `uv pip install megatron-core`。ソースから導入する場合は `git clone https://github.com/NVIDIA/Megatron-LM.git`、`cd Megatron-LM`、`uv pip install -e .` の順。

## 変更履歴

- 2026-12-05: 初回登録
