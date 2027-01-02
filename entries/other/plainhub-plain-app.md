---
name: "PlainApp"
genre: "other"
url: "https://github.com/plainhub/plain-app"
repo: "plainhub/plain-app"
license: "AGPL-3.0"
stars: 7541
language: "Kotlin"
created: "2021-10-17"
updated: "2027-01-02"
forks: 475
open_issues: 62
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 291580
archived: false
flags: ["unverified"]
risk_notes: "元投稿にある「登録不要」はREADMEの記載と一致するが、機能はビルド・端末・権限により異なる。Google Play版ではSMS・通話履歴へのアクセスが含まれないため、これらの機能にはF-Droid版またはGitHub版と権限許可が必要。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/bkdgiffug/status/2126546125603963018"]
fetched_at: "2027-01-02T05:57:59.215207+00:00"
---

# PlainApp

## 出来ること

- Android端末でブラウザアクセスを有効にし、同じWi-Fiに接続したPCのブラウザから、端末に表示されたアドレスを開いて管理する。ファイル操作、写真・動画・音楽の閲覧と再生、画面ミラーリング、通知表示、APKエクスポート、SMS・通話履歴・連絡先の機能が記載されている。機能はビルド、端末、許可した権限により異なる。

## 目的・背景

- PCに専用クライアントを入れず、ブラウザからAndroid端末へアクセスするアプリ。公式READMEには、ローカルブラウザアクセスでオンラインアカウントやクラウド中継を必要としないとある。

## 依存関係

- ソースからAndroidアプリをビルドする場合、JDK 21、Android SDK・NDK、rustup経由のRustが必要。Node.jsはREADMEに記載された機能パリティ確認に必要で、通常のAndroidビルドでは実行されない。

## 実行条件

- Android 9以降。PCとスマートフォンを同じWi-Fiネットワークに接続し、スマートフォン側でブラウザアクセスを有効にする。Google Play版ではSMS・通話履歴へのアクセスが含まれず、同機能にはF-Droid版またはGitHub版と要求権限の許可が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. スマートフォンとPCを同じWi-Fiに接続する。2. PlainAppをスマートフォンで開き、ブラウザアクセスを有効にする。3. スマートフォンに表示された完全なアドレスをPCのブラウザに入力する。サインイン要求に従い、端末で接続承認を求められた場合は承認する。

## 変更履歴

- 2027-01-02: 初回登録
