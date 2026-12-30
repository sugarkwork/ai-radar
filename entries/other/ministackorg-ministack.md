---
name: "MiniStack"
genre: "other"
url: "https://github.com/ministackorg/ministack"
repo: "ministackorg/ministack"
license: "MIT"
stars: 5282
language: "Python"
created: "2026-03-24"
updated: "2026-12-30"
forks: 584
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 37559
archived: false
flags: ["unverified"]
risk_notes: "READMEには60以上のAWSサービス対応、互換性、起動時間・メモリ使用量などの記述があるが、この審査では独立検証していない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138089996901143015"]
fetched_at: "2026-12-30T10:22:23.441806+00:00"
---

# MiniStack

## 出来ること

- 公式READMEによると、単一ポートで60以上のAWSサービスをエミュレートし、boto3、AWS CLI、Terraform、CDK、Pulumiなどから利用できる。アカウントIDとリージョンごとに状態を分離する機能、実際のPostgres/MySQLコンテナを起動するRDS、Redis/Valkeyを起動するElastiCache、Dockerコンテナを実行するECSも説明されている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、ローカル開発やCI/CD向けのAWSエミュレーターとして紹介し、LocalStack Communityの変更を背景に無料の代替として位置付けている。

## 依存関係

- READMEの起動例はPyPIまたはDockerを使う方法と、リポジトリをcloneしてDocker Composeで起動する方法を示す。RDS、ECS、Lambdaコンテナなど実インフラ機能のDocker例では `/var/run/docker.sock` をマウントしている。

## 実行条件

- READMEにはPython 3.10超のバッジ表記がある。PyPI利用時は `pip install ministack` の後に `ministack`、Docker利用時は `docker run -p 4566:4566 ministackorg/ministack` で起動する例がある。Docker Composeの場合はclone後に `docker compose up -d`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の最短例は `pip install ministack`、続けて `ministack`。Dockerの場合は `docker run -p 4566:4566 ministackorg/ministack`。READMEはアカウント、APIキー、サインアップは不要と記載している。

## 変更履歴

- 2026-12-30: 初回登録
