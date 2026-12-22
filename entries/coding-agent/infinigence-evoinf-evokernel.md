---
name: "EvoKernel"
genre: "coding-agent"
url: "https://github.com/infinigence/EvoInf-EvoKernel"
repo: "infinigence/EvoInf-EvoKernel"
stars: 40
forks: 5
open_issues: 3
size_kb: 1260
language: "Python"
created: "2026-12-16"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2134124076230955437"]
fetched_at: "2026-12-22T14:46:12.517995+00:00"
---

# EvoKernel

## 出来ること

- READMEによると、コーディングエージェントを隔離ワークスペースで動かし、実GPUでカーネルのテストとプロファイリングを行う。提出スナップショットをホスト側で評価し、タスクごとの最良コミットを追跡する。評価中もエージェントは編集を継続できる。

## 目的・背景

- GPUカーネル最適化の作業をエージェントに割り当て、同じタスク・時間予算・GPU条件で単一エージェントと複数エージェントの作業フローを比較するためのフレームワーク。READMEは実GPUでの評価を説明している。性能向上の程度はここでは確認していない。

## 依存関係

- READMEの初回手順ではGit、uv、Python 3.9以上、Docker Buildx、NVIDIA Container Toolkit、モデル提供元のAPIキーを使用する。例ではdatasetsとhuggingface-hubも追加する。

## 実行条件

- LinuxホストとNVIDIA GPUが必要。READMEはイメージ用に約40 GBと、データセット・実行成果物用の追加容量を案内している。GPUデーモンとCLIを別ターミナルで起動する。投稿にあるHuawei Ascend、MetaX、Hygon、Moore Threadsへの対応は、このリポジトリのREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --recurse-submodules https://github.com/infinigence/EvoInf-EvoKernel.git` で取得し、`cd EvoInf-EvoKernel`、`uv sync --no-dev`、`source .venv/bin/activate` を実行する。
2. `uv pip install datasets huggingface-hub`、`(cd bench_repo && bash scripts/download_data.sh)`、`ls bench_repo/data/benchmark bench_repo/data/flashinfer-trace` でデータを準備し、`bash infra/build.sh` でイメージを構築する。
3. `mkdir -p runs` の後、`hiker-gpud --allow "$PWD/runs" --gpus 0` を起動する。
4. 別ターミナルで仮想環境を有効化し、`hiker new ralph_loop_variants/basic` を実行する。生成された実行ディレクトリの `secrets.env` と `run.yaml` をREADMEの例に従って設定する。
5. `hiker run "$RUN"`、`hiker report "$RUN"`、`cat "$RUN/summary.tsv"` で実行結果を確認する。`RUN` は生成された実行ディレクトリに設定する。

## 変更履歴

- 2026-12-22: 初回登録
