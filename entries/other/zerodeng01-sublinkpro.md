---
name: "SublinkPro"
genre: "other"
url: "https://github.com/ZeroDeng01/sublinkPro"
repo: "ZeroDeng01/sublinkPro"
license: "MIT"
stars: 1988
language: "Go"
created: "2025-10-28"
updated: "2026-12-30"
forks: 278
open_issues: 2
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 72508
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2138470225653731713"]
fetched_at: "2026-12-31T06:41:38.426325+00:00"
---

# SublinkPro

## 出来ること

- 複数のプロキシ購読・ノードを管理し、購読の定期更新、ノード検出、速度・IP品質・サービス利用可否のチェック、ルールによるタグ付け、チェーンプロキシ設定、トラフィック監視を行う。Clash/Mihomo、Surgeなどの形式で購読を出力できるとREADMEに記載。Telegram Bot、スクリプト、MCP、AIテンプレート編集機能も案内されている。機能の記述はリポジトリREADMEによるもので、個別環境での動作や検出結果の精度は確認していない。

## 目的・背景

- 複数のプロキシ購読やノードの管理、検出、クライアント向け購読変換を一つのWebパネルにまとめるツール。READMEによると、sublinkXおよびsublinkEを基に再構築・機能追加したプロジェクトで、元プロジェクトとはデータベース互換性がない。READMEは個人開発・学習交流用として案内している。

## 依存関係

- READMEに記載された技術構成はGo、Gin、Gorm、およびReactベースのフロントエンド。デプロイにはDocker Composeを利用する手順が掲載されている。

## 実行条件

- READMEの推奨手順ではDocker Composeで `zerodeng/sublink-pro` イメージを起動し、ホストの8000番ポートをコンテナの8000番ポートへ接続する。データベースは既定でSQLite。MySQLまたはPostgreSQLは `SUBLINK_DSN`、設定ファイルの `dsn:`、または `--dsn` で指定できる。初期ログイン情報として `admin` / `123456` が記載され、導入後の変更を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker Compose例に従って `zerodeng/sublink-pro` イメージ、ポート8000、データ保存用ボリュームを設定し、`docker compose up -d` で起動する。表示された管理画面へアクセスして初期アカウントでログインし、初期パスワードを変更する。続いてノードを取り込み、検出設定と購読出力を構成する。

## 変更履歴

- 2026-12-31: 初回登録
