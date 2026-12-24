---
name: "Spoolman"
genre: "other"
url: "https://github.com/Donkie/Spoolman"
repo: "Donkie/Spoolman"
license: "MIT"
stars: 3224
language: "Python"
created: "2023-04-01"
updated: "2026-12-24"
forks: 354
open_issues: 219
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 100
size_kb: 8682
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2135952217601630398"]
fetched_at: "2026-12-24T07:31:48.408766+00:00"
---

# Spoolman

## 出来ること

- フィラメントの種類、メーカー、個別スプールの記録と在庫管理ができます。OctoPrint、Klipper/Moonrakerと連携し、印刷の進行に応じてスプール重量を更新するとREADMEに記載されています。Webクライアントでは在庫の検索・分類・絞り込み、カスタム項目の追加、QRコード付きラベルの設計と印刷が可能です。REST API、WebSocket、Prometheus連携、複数プリンター管理にも対応するとされています。

## 目的・背景

- 3Dプリンター用フィラメントスプールの在庫と使用状況を管理するセルフホスト型Webサービスです。メーカーやフィラメント情報を共有するコミュニティデータベースSpoolmanDBへの案内もあります。

## 依存関係

- 対応データベースとしてSQLite、PostgreSQL、MySQL、CockroachDBがREADMEに記載されています。個別の導入に必要な依存関係の詳細はREADMEに記載されていません。

## 実行条件

- セルフホスト型Webサービスです。インストール方法の詳細はREADMEからWikiのInstallationページへ案内されています。OSや具体的な実行条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは詳細な導入手順を掲載せず、WikiのInstallationページを参照するよう案内しています。導入後はWebクライアントでフィラメントやスプール情報を管理し、利用するプリンター環境に応じてMoonrakerまたはOctoPrintなどと連携します。

## 変更履歴

- 2026-12-24: 初回登録
