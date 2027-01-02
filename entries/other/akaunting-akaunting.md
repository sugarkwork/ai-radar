---
name: "Akaunting"
genre: "other"
url: "https://github.com/akaunting/akaunting"
repo: "akaunting/akaunting"
license: "unknown"
stars: 10424
language: "PHP"
created: "2017-06-21"
updated: "2027-01-01"
forks: 3054
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 89648
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137586120708038661"]
fetched_at: "2027-01-02T00:33:27.109736+00:00"
---

# Akaunting

## 出来ること

- 公式READMEはAkauntingを中小企業・フリーランサー向けのオンライン会計ソフトウェアと説明し、Laravel、VueJS、Tailwind、RESTful APIなどを利用すると記載しています。モジュール構造によりApp Storeを提供するとしています。

## 目的・背景

- 中小企業やフリーランサー向けの会計業務を扱うソフトウェアとして紹介されています。READMEには、大規模なデータや複数Webサーバー環境でキュー、共有キャッシュ・セッション、共有ファイルストレージを使う構成例もあります。

## 依存関係

- README記載の要件はPHP 8.2以上、アセットビルド用のNode.js 20・22・24、データベース（MariaDB、MySQL、PostgreSQL、SQLiteなど）、Webサーバー（Apache、Nginx、IISなど）、および別途案内されるライブラリです。

## 実行条件

- READMEの手順では、依存関係をインストールしてから `php artisan install` を実行します。Webサーバーのドキュメントルートは `public` ではなくプロジェクトルートに設定します。簡易実行には `php artisan serve` も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの記載順は、リポジトリをcloneし、`composer install`、`npm install`、`npm run dev` で依存関係とアセットを用意し、`php artisan install` でインストールする流れです。サンプルデータの投入は任意です。

## 変更履歴

- 2027-01-02: 初回登録
