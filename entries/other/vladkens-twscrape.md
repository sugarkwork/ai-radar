---
name: "twscrape"
genre: "other"
url: "https://github.com/vladkens/twscrape"
repo: "vladkens/twscrape"
license: "MIT"
language: "Python"
created: "2023-05-05"
updated: "2026-12-01"
forks: 358
open_issues: 16
commit_cadence: "daily"
size_kb: 7688
archived: false
flags: ["unverified"]
risk_notes: "READMEは、複数アカウントの利用はX/Twitterの利用規約が推奨していないと記載し、責任をもって利用するよう注意している。実用性・再現性は独立検証されていない。"
stars: 3028
commits_30d: 20
commits_90d: 40
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2128781372731146712"]
fetched_at: "2026-12-05T10:23:55.858134+00:00"
---

# twscrape

## 出来ること

- 公式READMEでは、X/Twitterの検索・GraphQL APIメソッド、非同期並行実行、Cookieを使ったアカウント設定、セッション保存、アカウントごとのプロキシ、レート制限時のアカウント切り替え、パース済みモデルまたは生APIレスポンスの取得を説明している。

## 目的・背景

- READMEによると、twscrapeは自身のアカウントプールを使い、セッションをSQLiteに保存してX/Twitterの検索・GraphQLエンドポイントを利用するライブラリとCLI。

## 依存関係

- READMEでは既定のHTTPバックエンドにcurl-cffiを使用し、環境変数TWS_HTTP_BACKEND=httpxでhttpxに切り替えられるとしている。

## 実行条件

- READMEは認証済みのX/Twitterアカウントを必須としている。Cookie設定にはauth_tokenとct0が必要。インストール例はpip install twscrape。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのCookie利用例：`unjar x.com -f header | twscrape add_cookie my_account`、続けて` t wscrape accounts`ではなく、`twscrape accounts`で登録状況を確認し、`twscrape search "from:xdevelopers lang:en" --limit=20`で検索する。Python API例では`API()`を作成し、`await api.pool.add_account_cookies("my_account", "auth_token=...; ct0=...")`でCookieを登録後、`api.search(...)`を利用する。実用性・再現性は未確認。

## 変更履歴

- 2026-12-05: 初回登録
