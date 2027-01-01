---
name: "pgAdmin 4"
genre: "other"
url: "https://github.com/pgadmin-org/pgadmin4"
flags: ["unverified"]
risk_notes: "ライセンスは提供された情報で確認できません。投稿は「open-source」と紹介していますが、README本文にはライセンス条件の記載がありません。 GitHub APIでライセンスを確認できていません。"
repo: "pgadmin-org/pgadmin4"
stars: 3988
forks: 966
open_issues: 180
size_kb: 385797
language: "Python"
created: "2017-02-20"
updated: "2027-01-01"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137618081476415741"]
fetched_at: "2027-01-01T21:43:56.491034+00:00"
---

# pgAdmin 4

## 出来ること

- READMEでは、PostgreSQL向けのpgAdmin3を再実装した管理ツールと説明されています。Webサーバー上でブラウザーから使う構成と、Electronランタイムを使ってワークステーション上で使う構成が記載されています。投稿者は、視覚的なインターフェースからデータベースへ接続・クエリ・管理できるツールとして紹介しています。

## 目的・背景

- READMEによると、pgAdmin 4は人気のあるpgAdmin3管理ツールの書き直しとして開発されています。

## 依存関係

- READMEの開発・実行準備ではNode.js 20以上、yarn、Python 3.9以上、PostgreSQLサーバーを前提条件として挙げています。

## 実行条件

- WebアプリケーションとしてWebサーバーとブラウザーでデプロイする方法、またはElectronベースのランタイムでワークステーション上に展開する方法がREADMEに記載されています。ソースからPython環境を準備する手順では、Python 3.9以上とPostgreSQLインストールのbinディレクトリ（psycopg3のビルド用にpg_configを利用可能にする）が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある開発環境の手順では、Node.js・yarn・Python・PostgreSQLを準備し、Webアセットをビルドした後、Python仮想環境を作成してrequirements.txtの依存パッケージを導入します。続いてweb/config_local.pyを設定し、web/setup.pyまたはweb/pgAdmin4.pyを実行します。これはソースからの開発環境構築手順です。

## 変更履歴

- 2027-01-01: 初回登録
