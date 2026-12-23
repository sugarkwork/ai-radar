---
name: "SLM Factory"
genre: "eval"
url: "https://github.com/evanly-gh/SLM_Factory"
repo: "evanly-gh/SLM_Factory"
flags: ["unverified"]
risk_notes: "README掲載のベンチマーク値やスマートフォン向けビルドについて、ここでは独立再現・実機検証をしていません。結果はREADMEに記された論文の主実験結果として扱います。"
stars: 11
forks: 2
open_issues: 2
size_kb: 89802
language: "C++"
created: "2026-06-11"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 87
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122798195780571559"]
fetched_at: "2026-12-23T06:27:25.512507+00:00"
---

# SLM Factory

## 出来ること

- READMEの説明では、タスクと対象スマートフォンを入力として、候補モデルのサイズ・量子化・学習データ・ハイパーパラメータを探索し、LoRAで調整したモデルを量子化済みの実行物で評価します。目標精度を満たす最小モデルを選ぶ構成です。

## 目的・背景

- スマートフォンのメモリ・ストレージや実測上の制約に合わせ、特定タスク用の小型言語モデルを作るためのエージェント型パイプラインとして説明されています。READMEは、評価ループや結果を論文「Mobile AI Factory: Building Specialized Language Models for Your Mobile Device」に関連づけています。

## 依存関係

- README記載の構成では、パイプラインにPython 3.11以上、GPU学習・量子化評価にCUDA GPUを使います。主なセットアップ対象はGPU学習・評価環境、CUDA対応llama.cpp、ローカル教師モデル用vLLM環境です。MNNバックエンドや評価指標用の環境も任意で用意できます。

## 実行条件

- READMEはSlurmクラスタを前提とし、セットアップスクリプトをログインノードではなくSlurmジョブ内で実行するよう案内しています。例示ランチャーはNVIDIA L40Sを2基要求し、別クラスタではGPU指定の変更が必要です。Python仮想環境などのセットアップ後、タスク別Slurmランチャーを`scripts/submit.sh`に渡して実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿う場合、`site.env.example`を`site.env`へコピーしてクラスタ設定を行い、`uv sync`、`scripts/setup_gpu_env.sh`、`scripts/build_llamacpp_cuda.sh`、`scripts/setup_vllm_env.sh`などを実行します。`.env.example`を`.env`へコピーして必要なAPIキーや設定を記入し、必要に応じてデータセットを準備した後、`scripts/submit.sh tests/pipeline/run_ner_bc5cdr_l40s.slurm`のようにタスクランチャーを投入します。実行にはSlurm環境とCUDA GPUが必要です。

## 変更履歴

- 2026-12-23: 初回登録
