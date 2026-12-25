---
name: "Huginn"
genre: "agent-framework"
url: "https://github.com/huginn/huginn"
repo: "huginn/huginn"
license: "MIT"
stars: 50905
language: "Ruby"
created: "2013-03-10"
updated: "2026-12-25"
forks: 4403
open_issues: 699
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 12711
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2123691501301489809"]
fetched_at: "2026-12-25T17:33:44.177028+00:00"
---

# Huginn

## 出来ること

- WebサイトやRSS、IMAPメールボックス、webhook、MQTTなどを監視し、イベントをエージェント間で受け渡して処理する。通知、投稿、ファイルの取得・変換・保存、テキストの要約・分類・翻訳、画像や音声の生成などを、README記載の連携先やOpenAI互換APIを使って構成できる。個々の機能の条件や利用先は、各エージェントと外部サービスに依存する。

## 目的・背景

- オンライン上の情報を読み取り、イベントを監視し、ユーザーに代わってアクションを実行する自前サーバー向けシステム。エージェントを有向グラフ状につないでイベントを伝播させる設計と説明されている。

## 依存関係

- 本番構成はWebプロセスとバックグラウンドワーカーに加え、MySQLまたはPostgreSQLを使用する。ローカル開発ではRuby依存関係を`bundle`、フロントエンド依存関係を`npm install`で導入し、Node.jsが必要とREADMEに記載。

## 実行条件

- 最短の試用方法として公式Dockerイメージを使う手順が記載されている。開発環境では`.env`の`APP_SECRET_TOKEN`設定、MySQLまたはPostgreSQL、DB作成・マイグレーション・seed、`bundle exec foreman start`が案内されている。本番は常時稼働ワーカーとデータベースが必要で、無料枠ではワーカーを維持できないとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerで試す場合は`docker run -it -p 3000:3000 ghcr.io/huginn/huginn`を実行する。ログに一度表示されるパスワードで`admin`としてログインする。永続化や外部DBを使う場合は公式Docker文書を参照する。

## 変更履歴

- 2026-12-25: 初回登録
