---
name: "Faraday"
genre: "other"
url: "https://github.com/infobyte/faraday"
repo: "infobyte/faraday"
stars: 6950
forks: 1100
open_issues: 16
size_kb: 235306
language: "Python"
created: "2013-11-06"
updated: "2026-11-27"
archived: false
license: "GPL-3.0"
commits_30d: 65
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dahaozi130/status/2126560483436339474"]
fetched_at: "2026-11-29T02:44:21.123017+00:00"
---

# Faraday

## 出来ること

- 脆弱性データを集約・正規化し、管理者や分析担当者向けの可視化を提供するとREADMEに記載されています。コンソール出力を解釈するプラグインと、XML・JSONなど既存成果物を取り込むレポートプラグインがあり、80以上のツールに対応するとREADMEは述べています。

## 目的・背景

- 脆弱性の発見後に情報を整理し、修 remediation の取り組みを進めるための管理ツールとして説明されています。コミュニティのツールをマルチユーザーで活用できるようにすることも目的として挙げられています。

## 依存関係

- READMEには、Dockerで動かす場合はPostgreSQLが必要とあります。PyPIから導入する方法、Docker Compose、Debian/RPMパッケージ、ソースからの導入方法も掲載されています。

## 実行条件

- README記載のPyPI手順は、faradaysecをインストールし、faraday-manage initdbを実行してからfaraday-serverを起動します。Docker Composeではdocker-compose.yamlを取得してdocker-compose upを実行します。詳細なプラットフォーム別条件はREADMEからは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker Compose手順は、docker-compose.yamlを取得してdocker-compose upを実行する方法です。設定のカスタマイズはREADMEが案内するDockerインストールガイドを参照してください。

## 変更履歴

- 2026-12-04: 初回登録
