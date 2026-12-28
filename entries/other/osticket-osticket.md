---
name: "osTicket"
genre: "other"
url: "https://github.com/osTicket/osTicket"
repo: "osTicket/osTicket"
stars: 4038
forks: 1869
open_issues: 1254
size_kb: 77427
language: "PHP"
created: "2013-08-12"
updated: "2026-12-02"
archived: false
license: "GPL-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137161697504682294"]
fetched_at: "2026-12-28T00:17:19.030082+00:00"
---

# osTicket

## 出来ること

- READMEによると、Webサイト、メール、電話から作成された問い合わせをチケットとして保存・割り当てし、複数の担当者がWebインターフェースで対応・整理・保管できる。

## 目的・背景

- 問い合わせと回答を一か所で管理する、オープンソースのサポートチケットシステム。

## 依存関係

- HTTPサーバー（Microsoft IISまたはApache）、PHP 8.2〜8.4、PHPのmysqli拡張、MySQL 5.5以上が必要。READMEではPHP 8.4を推奨。追加のPHP拡張とAPCuは推奨要件として記載されている。

## 実行条件

- Webサーバー上への配置が必要。README記載の要件はPHP 8.2〜8.4、mysqli拡張、MySQL 5.5以上。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 空のフォルダーで公式リポジトリをcloneし、`cd osTicket` の後に `php manage.php deploy --setup /var/www/htdocs/osticket/` を実行する。続いてWebサーバーから配置先を配信するよう設定し、ページを開いてインストールする。

## 変更履歴

- 2026-12-28: 初回登録
