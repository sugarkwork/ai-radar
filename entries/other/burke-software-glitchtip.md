---
name: "GlitchTip"
genre: "other"
url: "https://github.com/burke-software/GlitchTip"
repo: "burke-software/GlitchTip"
license: "MIT"
stars: 218
language: "Dockerfile"
created: "2021-02-15"
updated: "2026-02-10"
forks: 29
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137581339230749010"]
fetched_at: "2027-01-02T00:28:42.241724+00:00"
---

# GlitchTip

## 出来ること

- READMEでは、GlitchTipをDigitalOcean App PlatformまたはHerokuへデプロイする手順を案内している。DigitalOcean構成はweb、worker、migration job、PostgreSQL、Redisから成ると記載。

## 目的・背景

- READMEは、このリポジトリを一般的なissue tracking、wiki、deployment情報のためのメタリポジトリと説明している。Djangoバックエンド、Angularフロントエンド、公式ドキュメントへのリンクを掲載。

## 依存関係

- DigitalOcean App Platformの説明ではRedisが必要とされ、通知やイベント管理などに使うと記載。デプロイにはdoctlのインストールとログインが必要。

## 実行条件

- DigitalOcean App Platformの案内では、開始時の目安として512 MB RAM・1 vCPUのプランを挙げ、Redis用に1 GB RAM・1 vCPUのインスタンスを推奨している。HerokuではPostgreSQLとweb dynoの本番向けプランへのアップグレードを検討するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DigitalOceanでは、README記載のデプロイリンクからアプリを作成し、app-platform.yamlをローカルへコピーしてSECRET_KEYなどを設定する。Redisを作成し、REDIS_URLを合わせたうえで、doctl apps listでアプリIDを取得し、doctl apps update <app-id> --spec app-platform.yamlを実行する。HerokuではREADMEのDeployリンクからデプロイし、アプリ設定で環境変数を入力する。

## 変更履歴

- 2027-01-02: 初回登録
