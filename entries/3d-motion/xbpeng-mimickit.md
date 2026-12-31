---
name: "MimicKit"
genre: "3d-motion"
url: "https://github.com/xbpeng/MimicKit"
repo: "xbpeng/MimicKit"
license: "Apache-2.0"
stars: 2484
language: "Python"
created: "2025-10-08"
updated: "2026-12-21"
forks: 307
open_issues: 29
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 46607
archived: false
flags: ["unverified"]
risk_notes: "READMEにはrequirements.txtの依存パッケージ一覧や、別途取得するアセット・モーションデータの利用条件の詳細は記載されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138076099401654516"]
fetched_at: "2026-12-31T12:55:12.023857+00:00"
---

# MimicKit

## 出来ること

- 物理シミュレーションを使ったモーション模倣手法で、モーションコントローラーを学習・テストするフレームワーク。READMEにはDeepMimic、AMP、AWR、ASE、LCP、ADD、SMPの手法別説明への案内がある。学習時にシミュレーター、環境、エージェントの設定を指定し、学習ログやモデルを出力できる。

## 目的・背景

- モーション模倣用の手法をまとめた、依存関係を抑えた軽量なコードベースとしてREADMEで説明されている。より機能豊富でモジュール化されたフレームワークとしてProtoMotionsも紹介されている。

## 依存関係

- READMEではシミュレーターとしてIsaac Gym、Isaac Lab、Newtonを案内し、Isaac Labはv3.0.0-EA、Newtonはv1.6.1でテストしたと記載。`pip install -r requirements.txt`で依存関係を導入する手順があるが、個別パッケージ一覧はREADMEに記載されていない。

## 実行条件

- Pythonから`mimickit/run.py`を実行する。選択したシミュレーターに対応するengine設定、環境設定、エージェント設定が必要。READMEは、シミュレーターにより並列環境数の対応が異なること、分散学習では`cpu`または`cuda:{i}`デバイスを指定できることを説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Condaなどで専用Python環境を作成し、Isaac Gym、Isaac Lab、Newtonのいずれかを導入する。2. `pip install -r requirements.txt`を実行する。3. README記載のSharePointからアセットとモーションデータを取得し、`data/`へ展開する。4. 例として`python mimickit/run.py --mode train --num_envs 4096 --engine_config data/engines/isaac_gym_engine.yaml --env_config data/envs/deepmimic_humanoid_env.yaml --agent_config data/agents/deepmimic_humanoid_ppo_agent.yaml --visualize true --out_dir output/`で学習する。

## 変更履歴

- 2026-12-31: 初回登録
