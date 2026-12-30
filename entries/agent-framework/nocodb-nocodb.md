---
name: "NocoDB"
genre: "agent-framework"
url: "https://github.com/nocodb/nocodb"
flags: ["unverified"]
risk_notes: "元投稿はDeepScrapeのWeb抽出について述べているが、添付READMEはNocoDBのものであり、両者の関係は確認できない。NocoDBのライセンスと利用条件、自然言語の対応範囲は添付資料では不明。 GitHub APIでライセンスを確認できていません。"
repo: "nocodb/nocodb"
stars: 65867
forks: 5190
open_issues: 214
size_kb: 1536445
language: "TypeScript"
created: "2017-10-29"
updated: "2026-12-29"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/stretchcloud/status/2137909753577914375"]
fetched_at: "2026-12-30T01:25:27.307618+00:00"
---

# NocoDB

## 出来ること

- READMEによると、テーブル間の関連付け、複数形式のビュー、社内アプリやダッシュボード、自動化を構築できる。NocoAIによるテーブル・ワークフロー・ダッシュボードの作成と、組み込みMCPサーバー経由でのデータ利用も説明されている。

## 目的・背景

- 表計算から発展したチーム向けのデータベースや社内ツールを、段階的に構築するためのノーコード基盤。

## 依存関係

- READMEの自動インストーラーはDockerがなければ導入し、PostgreSQLとRedisを含むDocker Compose構成を生成すると説明している。DockerとSQLiteを使う導入例もある。

## 実行条件

- NocoDB Cloudまたは自身のサーバーで利用できる。READMEにはLinuxサーバー向け自動インストーラーとDockerによる導入例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDockerとSQLiteの例では、Dockerを用意し、`docker run -d --name noco -v "$(pwd)"/nocodb:/usr/app/data/ -p 8080:8080 nocodb/nocodb:latest` を実行する。実機での動作は未確認。

## 変更履歴

- 2026-12-30: 初回登録
