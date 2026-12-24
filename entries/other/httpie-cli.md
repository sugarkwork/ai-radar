---
name: "HTTPie CLI"
genre: "other"
url: "https://github.com/httpie/cli"
repo: "httpie/cli"
license: "BSD-3-Clause"
stars: 38766
language: "Python"
created: "2012-02-25"
updated: "2024-12-17"
forks: 4080
open_issues: 388
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6925
archived: false
flags: ["unverified"]
risk_notes: "READMEはリポジトリの最新更新時期や直近のコミット数を説明していません。提供された計測値では最終更新が2024-12-17、直近30日・90日のコミット数がともに0です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135730896804483250"]
fetched_at: "2026-12-24T05:26:34.200149+00:00"
---

# HTTPie CLI

## 出来ること

- HTTPリクエストの作成・送信、整形・色付き出力、JSON、フォームやファイルのアップロード、HTTPS、プロキシ、認証、任意のリクエストデータ、カスタムヘッダー、セッション保存、ダウンロードに対応するとREADMEに記載されています。

## 目的・背景

- Webサービスとのコマンドライン上のやり取りを使いやすくすることを目的とし、APIやHTTPサーバーのテスト、デバッグ、一般的な操作向けとREADMEに説明されています。

## 依存関係

- READMEには依存関係の詳細な記載がありません。

## 実行条件

- READMEには対応OSや実行環境の詳細な記載がありません。インストール手順へのリンクはありますが、添付README内では条件を確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例として `https httpie.io/hello` でリクエストを送信できます。HTTPメソッド・ヘッダー・JSONデータの例は `http PUT pie.dev/put X-API-Token:123 name=John` です。オフラインモードでは `http --offline pie.dev/post hello=offline` のように、送信せずリクエストを組み立てて表示できます。

## 変更履歴

- 2026-12-24: 初回登録
