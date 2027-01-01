---
name: "MAPPO (on-policy)"
genre: "other"
url: "https://github.com/marlbenchmark/on-policy"
repo: "marlbenchmark/on-policy"
license: "MIT"
stars: 2152
language: "Python"
created: "2021-02-23"
updated: "2024-07-18"
forks: 389
open_issues: 33
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 240
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:28:45.670189+00:00"
---

# MAPPO (on-policy)

## 出来ること

- 協調型マルチエージェントゲーム向けのMAPPO実装を提供します。READMEではStarCraft II（SMAC、SMAC v2）、Hanabi、Multiagent Particle-World Environments（MPE）、Google Research Football（GRF）を対応環境として挙げています。既定では全エージェントがポリシーを共有します。

## 目的・背景

- 論文「The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games」で使用された実装です。READMEは、再現時にロールアウトスレッド数、エピソード長、PPO epoch、ミニバッチ数、clip項などの重要な設定を確認するよう案内し、環境・シナリオ別の学習スクリプトを掲載しています。

## 依存関係

- READMEの導入例はPython 3.6.1、PyTorch 1.5.1、torchvision 0.6.1、CUDA 10.1です。CUDAの版は固定依存ではないと説明されています。環境に応じて追加設定が必要で、StarCraft IIではゲーム本体とSMAC Maps、Hanabiではcffi・CMake・ビルド環境、GRFでは別リポジトリの導入手順が案内されています。README自身がrequirements.txtには冗長な依存がある可能性を述べています。

## 実行条件

- READMEの例はConda環境でのインストール後、リポジトリをeditable installし、環境別の学習スクリプトを実行します。GPUなしや異なるCUDA版についてはPyTorchの導入案内を参照するよう記載されています。Weights & Biasesを使う場合は登録とログインが必要で、コマンドラインまたはスクリプトに`--use_wandb`を指定するとTensorBoardを使うと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Python 3.6.1のConda環境を作成し、案内されたPyTorchを導入してから`pip install -e .`を実行します。環境別の前提を設定した後、`onpolicy/scripts`へ移動し、例として`chmod +x ./train_mpe.sh`、`./train_mpe.sh`を実行します。学習結果は`onpolicy/scripts/results`に保存されます。

## 変更履歴

- 2027-01-01: 初回登録
