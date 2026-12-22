---
name: "Diffusion Policy"
genre: "3d-motion"
url: "https://github.com/real-stanford/diffusion_policy"
repo: "real-stanford/diffusion_policy"
stars: 4785
forks: 871
open_issues: 116
size_kb: 12915
language: "Python"
created: "2023-03-07"
updated: "2024-12-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134939431257907383"]
fetched_at: "2026-12-21T13:29:34.896134+00:00"
---

# Diffusion Policy

## 出来ること

- 拡散モデルを用いたロボット動作方策の学習・評価用リポジトリ。READMEでは状態ベースと画像ベースのColab、Push-Tの学習手順、実験設定・ログ・チェックポイントを案内している。

## 目的・背景

- ロボットの観測から動作を生成する方策を学習し、シミュレーションや実機で評価する研究実装。著者は論文の実験を再現するための設定とログを公開していると説明している。

## 依存関係

- シミュレーションではCondaまたはMamba、NVIDIA GPU、MuJoCo用のOSパッケージを使用する。実機のPush-TにはUR5、RealSense D415、SpaceMouseなどと専用Conda環境が必要とされる。

## 実行条件

- READMEはベンチマーク再現にNVIDIA GPU搭載Linuxを指定。macOS環境は開発用で、ベンチマークの完全な対応はない。実機環境にはUbuntu 20.04.3でのテスト記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手軽に試す場合はREADMEのstateまたはvision用Colabを開く。ローカル学習では conda env create -f conda_environment.yaml で環境を作成し、conda activate robodiff で有効化する。READMEに従いPush-Tデータと実験config.yamlを取得し、W&Bのログイン後、掲載の train.py コマンドで学習する。

## 変更履歴

- 2026-12-22: 初回登録
