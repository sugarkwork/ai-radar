---
name: "pg-boss"
genre: "other"
url: "https://github.com/timgit/pg-boss"
repo: "timgit/pg-boss"
stars: 4240
forks: 325
open_issues: 21
size_kb: 24745
language: "TypeScript"
created: "2016-02-27"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136169284992970858"]
fetched_at: "2026-12-25T05:23:33.640529+00:00"
---

# pg-boss

## 出来ること

- Node.jsからジョブを登録・処理できる。READMEには定期実行、再試行、優先度、デッドレターキュー、依存ジョブの制御が記載されている。

## 目的・背景

- メール送信やレポート生成などの処理をバックグラウンドに移す用途。作者はPostgreSQLを既に運用するチームに適すると説明している。

## 依存関係

- READMEの要件はNode.js 22.12以上またはBun、およびPostgreSQL 13以上。

## 実行条件

- PostgreSQLへの接続文字列を指定する。READMEではSKIP LOCKEDを利用した並行ジョブ取得を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmでpg-bossを導入し、READMEの例に従ってPgBossに接続文字列を渡す。start()、createQueue()、send()、work()の順に呼び出してジョブを処理する。

## 変更履歴

- 2026-12-25: 初回登録
