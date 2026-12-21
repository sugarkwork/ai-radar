---
name: "Unitree RL GYM"
genre: "other"
url: "https://github.com/unitreerobotics/unitree_rl_gym"
repo: "unitreerobotics/unitree_rl_gym"
license: "BSD-3-Clause"
stars: 3717
language: "Python"
created: "2023-10-11"
updated: "2025-07-25"
forks: 625
open_issues: 65
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 58209
archived: false
flags: ["unverified"]
risk_notes: "READMEはインストール手順を別のsetup.mdに案内していますが、その内容は今回確認できていません。依存関係と実行環境の詳細は不明です。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:15:20.561712+00:00"
---

# Unitree RL GYM

## 出来ること

- READMEによると、Unitree Go2、H1、H1_2、G1向けに強化学習を使ったモーション制御を扱います。学習済みポリシーの再生、MuJoCoでのSim2Sim、実機へのSim2Real展開の手順も掲載されています。

## 目的・背景

- READMEは、シミュレーション環境で報酬を最大化するポリシーを学習し、再生で確認した後、別シミュレーターや実機へ展開する流れを説明しています。

## 依存関係

- READMEはインストールと設定の詳細を`doc/setup_en.md`に案内しています。今回確認できたREADME本文だけでは、必要な依存関係の全容は分かりません。

## 実行条件

- README記載のコマンドでは、学習と再生に`--task`（go2、g1、h1、h1_2）を指定します。MuJoCo実行では設定ファイル名を指定し、実機展開ではロボットに接続したネットワークインターフェース名と設定ファイル名を指定します。インストール手順や詳細な環境要件はsetup.mdおよび各ガイドの確認が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 学習は`python legged_gym/scripts/train.py --task=xxx`、学習結果の再生は`python legged_gym/scripts/play.py --task=xxx`。MuJoCoでの例は`python deploy/deploy_mujoco/deploy_mujoco.py g1.yaml`です。実機展開コマンドは`python deploy/deploy_real/deploy_real.py {net_interface} {config_name}`で、READMEは事前にロボットをdebug modeにするよう案内しています。これらはREADMEに記載された手順で、ここでは実行検証していません。

## 変更履歴

- 2026-12-21: 初回登録
