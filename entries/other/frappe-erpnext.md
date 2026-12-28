---
name: "ERPNext"
genre: "other"
url: "https://github.com/frappe/erpnext"
repo: "frappe/erpnext"
license: "GPL-3.0"
stars: 42572
language: "Python"
created: "2011-06-08"
updated: "2026-12-28"
forks: 13936
open_issues: 1744
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2217350
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137506093479899398"]
fetched_at: "2026-12-28T12:51:56.969233+00:00"
---

# ERPNext

## 出来ること

- READMEでは、会計、在庫・受注管理、製造、資産管理、プロジェクト管理を備えるERPとして紹介されています。

## 目的・背景

- 請求、在庫、人員など事業の日常業務を一つのシステムで扱うことを目的としています。機能の説明はリポジトリREADMEの記載に基づきます。

## 依存関係

- README記載の評価用Docker構成にはDocker、Docker Compose v2、gitが必要です。

## 実行条件

- READMEは評価用の使い捨て環境として、frappe/frappe_dockerをcloneし、`docker compose -f pwd.yml up -d`を実行してポート8080で開く手順を案内しています。カスタムアプリの導入には対応しないと明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 評価用環境は、READMEの案内に従い`git clone https://github.com/frappe/frappe_docker`、`cd frappe_docker`、`docker compose -f pwd.yml up -d`を実行します。サイト作成後、ブラウザーからポート8080を開きます。これは評価用で、破棄を想定した構成です。

## 変更履歴

- 2026-12-28: 初回登録
