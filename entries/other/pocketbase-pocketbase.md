---
name: "PocketBase"
genre: "other"
url: "https://github.com/pocketbase/pocketbase"
repo: "pocketbase/pocketbase"
license: "MIT"
stars: 61591
language: "Go"
created: "2022-07-05"
updated: "2026-10-26"
forks: 3781
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 26
size_kb: 147003
archived: true
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文はPocketBaseを「A lightweight backend with database, authentication and file storage」と説明しているが、添付された公式READMEはSQLite、ファイル・ユーザー管理等を記載する一方、認証という語を明示していないため、認証機能の個別主張はこの資料では確認できない。またREADME冒頭はリポジトリ移転を告知している。 README冒頭にリポジトリ移転の告知がある。READMEではv1.0.0到達前は完全な後方互換性が保証されないと説明している。測定値ではarchived=trueかつ最終pushは2026-10-26。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135786009514107284"]
fetched_at: "2026-12-24T05:15:39.143786+00:00"
---

# PocketBase

## 出来ること

- SQLite組み込みデータベース、リアルタイム購読、ファイル・ユーザー管理、管理画面UI、REST風APIを含むGo製バックエンド。単体アプリまたはGoライブラリとして利用できる。

## 目的・背景

- バックエンドの反復的なセットアップを減らすためのオープンソース構成要素として、元投稿が紹介している。機能の説明は公式READMEに基づく。

## 依存関係

- Goライブラリとして利用する場合はGo 1.27以上が必要とREADMEに記載。単体アプリ利用では、READMEは対応環境向けのビルド済み実行ファイルをReleasesから取得する手順を案内している。

## 実行条件

- 単体アプリは対応プラットフォーム向け実行ファイルを取得・展開し、`./pocketbase serve` を実行する。Goライブラリとしての最小例は `go mod init` と `go mod tidy` の後に `go run main.go serve` で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 単体利用: Releasesから環境向け実行ファイルを取得して展開し、展開先で `./pocketbase serve` を実行。Goライブラリ利用: `main.go` に `pocketbase.New()` を使う最小例を置き、`go mod init myapp && go mod tidy`、続いて `go run main.go serve` を実行する。

## 変更履歴

- 2026-12-24: 初回登録
