---
name: "drawDB"
genre: "other"
url: "https://github.com/drawdb-io/drawdb"
repo: "drawdb-io/drawdb"
stars: 40533
forks: 3407
open_issues: 297
size_kb: 8043
language: "JavaScript"
created: "2023-07-16"
updated: "2026-12-19"
archived: false
license: "AGPL-3.0"
commits_30d: 18
commits_90d: 52
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2133564811107528738"]
fetched_at: "2026-12-25T06:25:20.068768+00:00"
---

# drawDB

## 出来ること

- READMEによると、ブラウザーでデータベースのER図を編集し、SQLスクリプトのインポート・エクスポートやマイグレーション生成ができる。アカウント作成なしで利用できると説明されている。

## 目的・背景

- データベースのエンティティと関係を図で設計し、SQLとの受け渡しに利用するエディター。

## 依存関係

- ローカル開発とビルドの手順では npm を使用する。ファイル共有を有効にする場合は drawdb-server と環境変数の設定が別途必要。

## 実行条件

- 公開版はブラウザーで利用可能。ローカル開発には Git と npm、Docker版のビルド・起動には Docker を使用する。READMEには各ツールの最低バージョンの記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルでは `git clone https://github.com/drawdb-io/drawdb`、`cd drawdb`、`npm install`、`npm run dev` の順に実行する。Dockerではリポジトリ内で `docker build -t drawdb .`、`docker run -p 3000:80 drawdb` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
