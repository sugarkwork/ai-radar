---
name: "Datasette"
genre: "other"
url: "https://github.com/simonw/datasette"
repo: "simonw/datasette"
license: "Apache-2.0"
stars: 11853
language: "Python"
created: "2017-10-23"
updated: "2026-12-24"
forks: 1051
open_issues: 717
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16928
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133838427204514025"]
fetched_at: "2026-12-24T18:32:56.386017+00:00"
---

# Datasette

## 出来ること

- データを対話的に探索できるウェブサイトとAPIとして公開する。READMEではSQLiteデータベースを指定してローカルで閲覧する方法、およびHerokuやGoogle Cloud Runへ公開する方法を案内している。

## 目的・背景

- データジャーナリスト、博物館のキュレーター、アーキビスト、自治体、科学者、研究者など、共有したいデータを持つ人向けのツールとして説明されている。

## 依存関係

- READMEにはPython 3.11以上が必要と記載されている。

## 実行条件

- README記載の基本例は `datasette serve path/to/database.db`。サーバーはポート8001で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install datasette` でインストールし、`datasette serve path/to/database.db` を実行する。READMEではHomebrewによる導入例と、Dockerなどを含む詳細な導入手順への案内もある。

## 変更履歴

- 2026-12-24: 初回登録
