---
name: "Agent Lightning"
genre: "agent-framework"
url: "https://github.com/microsoft/agent-lightning"
repo: "microsoft/agent-lightning"
license: "MIT"
stars: 19215
language: "Python"
created: "2025-06-18"
updated: "2026-12-18"
forks: 1752
open_issues: 207
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 32
size_kb: 50637
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク改善値はREADMEに記載されたプロジェクト側の報告で、ここでは独立に検証していない。READMEの導入例はCUDA 13.0環境を前提としており、実行にはverl/vLLM等の構成が関係する。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136568163445952867"]
fetched_at: "2026-12-25T22:36:44.924489+00:00"
---

# Agent Lightning

## 出来ること

- 実際のツール、コンテキスト、制御フロー、環境を含むエージェントハーネスを使ったエージェント強化学習の構成を提供する。READMEでは、v1.0のプロキシ経由でエージェントを接続し、学習データを収集する構成と、Kubernetes Jobsでの実行を案内している。

## 目的・背景

- 既存のエージェントの実行環境を保ったまま、強化学習でエージェントを訓練することを目的とする。README記載のSWE-bench Verifiedの改善値はプロジェクト側の報告である。

## 依存関係

- READMEのCUDA 13.0向けインストール例では、`uv sync`の後に`bash scripts/setup_verl.sh 0.8.0 cu130`を実行する。アーキテクチャ説明ではTrainerがverlとvLLMを使用するとしている。

## 実行条件

- READMEの導入例はCUDA 13.0マシンを対象としている。Rollout ControllerはエージェントをローカルまたはKubernetes Jobsとして実行できると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で`uv sync`を実行し、CUDA 13.0環境向けに`bash scripts/setup_verl.sh 0.8.0 cu130`を実行する。詳細な環境設定はREADMEが案内するInstallation Guideを参照。

## 変更履歴

- 2026-12-25: 初回登録
