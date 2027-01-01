---
name: "Form.io"
genre: "other"
url: "https://github.com/formio/formio"
repo: "formio/formio"
license: "OSL-3.0"
stars: 2329
language: "JavaScript"
created: "2015-10-10"
updated: "2026-11-18"
forks: 764
open_issues: 62
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 26141
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137633432729751688"]
fetched_at: "2027-01-01T22:16:32.062728+00:00"
---

# Form.io

## 出来ること

- READMEによると、Form.ioはフォームとAPIを組み合わせたプラットフォームのコアエンジンです。ドラッグ＆ドロップのフォームビルダーでデータ管理アプリケーションを作り、Angular.jsまたはReactアプリに`<formio>`要素で埋め込めます。

## 目的・背景

- READMEでは、フォームとAPIを組み合わせ、serverlessアプリケーション向けのデータ管理アプリを構築する用途として説明されています。

## 依存関係

- 手動インストール手順ではNode.jsとMongoDBが必要とされています。Docker Composeでの起動方法もREADMEに記載されています。

## 実行条件

- 手動起動はMongoDBを起動した状態で、リポジトリ内から`yarn`、`yarn build`、`yarn start`を実行する手順です。開発時の自動再起動には`npm run start:dev`が記載されています。Docker Composeでは`docker-compose up -d`を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerをインストールし、リポジトリのディレクトリで`docker-compose up -d`を実行します。手動起動の場合はNode.jsとMongoDBを用意してMongoDBを起動し、リポジトリ内で`yarn`、`yarn build`、`yarn start`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
