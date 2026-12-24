---
name: "InstantGS"
genre: "other"
url: "https://github.com/jonggul2/InstantGS"
repo: "jonggul2/InstantGS"
stars: 136
forks: 12
open_issues: 1
size_kb: 3020
language: "C++"
created: "2026-11-25"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/unclear_obscura/status/2136082532777296227"]
fetched_at: "2026-12-24T21:27:09.344991+00:00"
---

# InstantGS

## 出来ること

- 3D Gaussian Splattingでシーンを学習し、評価・レンダリングする。学習済みシーンを対話型Vulkanビューアで表示できる。READMEはRTX 5090でのベンチマーク結果を掲載している。

## 目的・背景

- READMEによると、3DGSの学習アルゴリズムとGPU実行の両方を再設計し、サブ秒の学習を目指す公式実装。

## 依存関係

- Linux、Compute Capability 8.0（Ampere）以降のNVIDIA GPU、ドライバー575以降が必要。conda環境にCUDA 12.9、PyTorch 2.8、コンパイラーが含まれ、環境作成時にGPU向けCUDA拡張とビューアをコンパイルする。

## 実行条件

- README記載の要件はLinux、NVIDIA GPU（Compute Capability 8.0以降）、ドライバー575以降。ベンチマークはRTX 5090で実施したとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`conda env create --file environment.yml`、`conda activate instantgs`を実行する。データセットを`data/`以下に配置後、全シーンは`python full_eval.py`、単一シーンはREADME記載の`python train.py`コマンドで学習し、`python render.py -m output/bicycle`でレンダリングできる。ビューアは`instantgs-viewer -m output/bicycle`で起動する。

## 変更履歴

- 2026-12-24: 初回登録
