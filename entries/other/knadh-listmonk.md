---
name: "listmonk"
genre: "other"
url: "https://github.com/knadh/listmonk"
repo: "knadh/listmonk"
stars: 24837
forks: 2931
open_issues: 70
size_kb: 55834
language: "Go"
created: "2019-06-26"
updated: "2026-12-25"
archived: false
license: "AGPL-3.0"
commits_30d: 83
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136195960577392831"]
fetched_at: "2026-12-25T05:26:48.360660+00:00"
---

# listmonk

## 出来ること

- ニュースレターとメーリングリストをセルフホストで管理できる。単一バイナリとして配布され、データ保存にはPostgreSQLを使用する。バックエンドはGo、フロントエンドはVueとBuefyで構成される。

## 目的・背景

- ニュースレターとメーリングリストの管理環境を自分のサーバーに設置するためのソフトウェア。公式READMEはDockerとバイナリの導入方法を案内している。メール到達率の改善効果はREADMEでは確認できない。

## 依存関係

- データストアにPostgreSQLを使用する。Docker方式ではDocker Composeを使用する。開発構成はGo、Vue、Buefyと記載されている。

## 実行条件

- Dockerイメージはlistmonk/listmonk:latest。バイナリ方式では設定ファイルconfig.tomlを生成・編集し、PostgreSQLの初期化または更新を行う。対応OSや各依存ソフトの最低バージョンは添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker方式では公式リポジトリのdocker-compose.ymlを取得し、docker compose up -dを実行する。バイナリ方式では最新版を展開し、./listmonk --new-configで設定を生成して編集する。新規DBには./listmonk --install、既存DBの更新には./listmonk --upgradeを使い、最後に./listmonkを起動する。

## 変更履歴

- 2026-12-25: 初回登録
