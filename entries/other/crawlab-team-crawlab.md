---
name: "Crawlab"
genre: "other"
url: "https://github.com/crawlab-team/crawlab"
repo: "crawlab-team/crawlab"
license: "BSD-3-Clause"
stars: 12310
language: "Go"
created: "2019-02-10"
updated: "2026-12-07"
forks: 1882
open_issues: 168
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 24943
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "公式READMEがアーカイブ状態と未修正の既知セキュリティ問題を明記し、信頼できないネットワークへの公開を避けるよう警告している。 確認結果（公式READMEとの相違）: 投稿はCrawlabを現行の選択肢として紹介しているが、公式READMEはオープンソース版がアーカイブ済みで読み取り専用、修正や新リリースを受けないと明記している。 公式READMEによると、このオープンソースリポジトリはアーカイブ済みで読み取り専用となり、バグ・セキュリティ修正と新リリースは提供されない。READMEは既知の未修正セキュリティ問題を挙げ、信頼できないネットワークに公開しないよう警告している。READMEにはQuick Startとしてdocker-composeの事前インストールを求める手順があるが、実行条件や依存関係の全容はここで提供された資料だけでは確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:20:46.215037+00:00"
---

# Crawlab

## 出来ること

- 公式READMEは、CrawlabをGolangベースの分散Webクローラー管理プラットフォームと説明している。Python、NodeJS、Go、Java、PHPなどの言語や、Scrapy、Puppeteer、Seleniumなどのクローラーフレームワークをサポートすると記載。masterノードがタスクをスケジュールし、workerノードがクロールタスクを実行する構成で、ノードを増やして水平拡張できるとしている。

## 目的・背景

- READMEの説明では、Crawlabはクローラーの管理、タスク実行、結果・ログの保存を分散構成で扱う。masterはフロントエンド/API、workerとの通信、spiderの配置、タスクスケジューリングを担い、MongoDBはノード・spider・タスク・スケジュール等を保存する。SeaweedFSはファイル同期とタスクログ保存に使われる。これらはREADMEの記述であり、独立した動作検証ではない。

## 依存関係

- READMEのDocker Compose例では、MongoDB 4.2をサービスとして構成し、masterとworkerのコンテナを起動する。Quick Startは事前にdocker-composeをインストールするよう記載している。README本文だけでは、全依存関係や現行環境での互換性は確定できない。

## 実行条件

- READMEのQuick Startは、`crawlab-team/examples`をcloneし、`examples/docker/basic`へ移動して`docker-compose up -d`を実行する手順を示す。READMEはdocker-composeの事前インストールを条件としている。オープンソース版はアーカイブ済みで、READMEは既知の未修正セキュリティ問題があるため、信頼できないネットワークに公開しないよう警告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のQuick Start: 1) docker-composeを用意する。2) `git clone https://github.com/crawlab-team/examples`を実行する。3) `cd examples/docker/basic`で移動する。4) `docker-compose up -d`を実行する。これはREADMEに掲載された手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-24: 初回登録
