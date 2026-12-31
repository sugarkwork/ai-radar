---
name: "Requests"
genre: "other"
url: "https://github.com/psf/requests"
repo: "psf/requests"
license: "Apache-2.0"
stars: 55109
language: "Python"
created: "2011-02-13"
updated: "2026-12-28"
forks: 10612
open_issues: 265
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 6
size_kb: 13505
archived: false
flags: ["unverified"]
risk_notes: "定期実行、データ保存、重複排除、通知、公開データソースの利用条件はRequests単体の機能としてREADMEに記載されていない。投稿にある情報助手の例は、Requestsに加えて別の仕組みが必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/DesertCamelX/status/2138588978878074924"]
fetched_at: "2026-12-31T13:52:04.406496+00:00"
---

# Requests

## 出来ること

- PythonからHTTP/1.1リクエストを送信し、WebサイトやHTTP APIから応答を取得できる。公式READMEには、セッションとCookieの保持、認証、タイムアウト、ストリーミングダウンロード、JSON応答の取得などが記載されている。

## 目的・背景

- RequestsはPython向けのHTTPライブラリ。投稿では企業の公告や財報などを集める情報助手の例を挙げているが、定期実行・保存・通知は別途組み合わせる構成として述べられている。

## 依存関係

- 添付READMEには依存パッケージの一覧や実行時の外部サービス要件は記載されていない。

## 実行条件

- 公式READMEではPython 3.10以降を公式サポート対象としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のインストール手順: `python -m pip install requests`。利用例: `import requests` の後に `requests.get(url)` でHTTP GETリクエストを送る。

## 変更履歴

- 2026-12-31: 初回登録
