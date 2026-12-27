---
name: "QOKit (Quantum Optimization Toolkit)"
genre: "finance-quant"
url: "https://github.com/jpmorganchase/QOKit"
repo: "jpmorganchase/QOKit"
license: "Apache-2.0"
stars: 101
language: "Python"
created: "2023-04-13"
updated: "2026-06-17"
forks: 42
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 83877
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する対象は量子最適化・QAOAのシミュレーションと回路生成であり、金融市場データ分析や売買判断の機能は記載されていない。投稿の「quant analyst」文脈だけから金融分析機能を推定しない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:46:13.137219+00:00"
---

# QOKit (Quantum Optimization Toolkit)

## 出来ること

- QAOA（Quantum Approximate Optimization Algorithm）のベンチマーク向けCPU・GPUシミュレータを提供し、量子ハードウェアで実行するための対応量子回路を生成するスクリプトも含む。READMEはMax-k-XOR-SATモジュールについて、D正則・k一様ハイパーグラフのQAOA期待値を対称テンソル縮約で計算し、計算量を O(p · 4^p)、インスタンスサイズに依存しないと説明している。これはREADME記載の説明で、独立した性能測定ではない。

## 目的・背景

- 量子最適化シミュレータのベンチマークと量子ハードウェア実行用回路の生成を目的とする。READMEはSC ’23 Workshopsの論文をソフトウェアの引用先として案内している。

## 依存関係

- 基本インストールにはPython 3.10以上とpip 23以上が必要。GPUシミュレーションにはCUDA 12系向けの追加依存関係があり、他のCUDA版ではCuPyの導入手順を参照するようREADMEに記載。追加機能として、商用IPソルバー用LP生成、JAX CPU/GPUバックエンド、BOBYQAを使う角度最適化向けのオプション依存関係がある。

## 実行条件

- 仮想環境の作成後、リポジトリをcloneして `pip install -e .` でインストールする手順がREADMEにある。C++バックエンドはcmakeとC++17コンパイラがあればインストール時にビルドされ、cmakeがない場合はスキップされる。C++バックエンドを使えない場合はJAXバックエンドを導入する方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、`python -m venv qokit`、仮想環境を有効化、`pip install -U pip`、`git clone https://github.com/jpmorganchase/QOKit.git`、`cd QOKit/`、`pip install -e .`。GPUやJAXなどの機能にはREADME記載の追加extrasが必要。

## 変更履歴

- 2026-12-27: 初回登録
