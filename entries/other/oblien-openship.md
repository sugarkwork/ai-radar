---
name: "Openship"
genre: "other"
url: "https://github.com/oblien/openship"
repo: "oblien/openship"
license: "Apache-2.0"
stars: 15557
language: "TypeScript"
created: "2026-03-05"
updated: "2026-12-12"
forks: 1425
open_issues: 168
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 233982
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるNode.js・Python・Go・Rust等の自動判別や、データベース・CDN・メール・バックアップ・ログ監視の内蔵は、提供されたREADME部分では確認できない。READMEによると、同一サーバーでアプリをホストするComposeモードはLinuxかつDockerがある場合の既定で、それ以外はSSH先またはCloudへのデプロイを行うbareモード。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/bkdgiffug/status/2121401979234816439"]
fetched_at: "2026-12-12T22:21:19.431156+00:00"
---

# Openship

## 出来ること

- 公式READMEは、CI/CDを内蔵したオープンソースのセルフホスト型デプロイ基盤と説明している。リポジトリを指定してビルド・配信・ルーティング・TLS終端を行い、デスクトップアプリ、Webダッシュボード、CLIから操作できる。LinuxでDockerを使うComposeモードは、Postgres、Redis、API、ダッシュボード、OpenResty edgeを起動し、同じサーバー上でアプリをホストする。READMEにあるのは公式の機能説明であり、独立した実機検証ではない。

## 目的・背景

- 自分のサーバーでアプリを運用するためのデプロイ基盤。READMEは、常時稼働のセルフホストサーバーを使う場合と、ローカルで動くデスクトップアプリからSSH経由でサーバーを操作する場合を案内している。

## 依存関係

- README記載のセルフホストCLIは `curl -fsSL https://get.openship.io | sh` または `npm i -g openship` でインストールできる。npm経由ではNode.js 22以上が必要。インストールスクリプトはシステムのNode.jsが22未満の場合に独自のNode.jsを用意する。ComposeモードにはDockerが必要。

## 実行条件

- `openship up` はLinuxでDockerがある場合に既定でComposeモード、それ以外ではbareモード。Composeモードは同じマシンでアプリをホストし、bareモードはSSH先またはCloudへデプロイする常時稼働のコントロールプレーンとして説明されている。セルフホストのインスタンスにはログインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のセルフホスト手順：`curl -fsSL https://get.openship.io | sh`（またはNode.js 22以上の環境で `npm i -g openship`）を実行し、`openship` を起動して対話式セットアップを行う。CIやヘッドレス環境では `openship up` を実行する。プロジェクトでは `cd your-project`、`openship init`、`openship deploy` の順に実行する。これはREADMEに記載された手順で、実用・再現性は独立検証していない。

## 変更履歴

- 2026-12-12: 初回登録
