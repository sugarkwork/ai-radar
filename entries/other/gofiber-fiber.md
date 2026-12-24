---
name: "Fiber"
genre: "other"
url: "https://github.com/gofiber/fiber"
repo: "gofiber/fiber"
license: "MIT"
stars: 41191
language: "Go"
created: "2020-01-16"
updated: "2026-12-24"
forks: 2203
open_issues: 28
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 62976
archived: false
flags: ["unverified"]
risk_notes: "公式READMEはGo 1.26以上を要求する。投稿の「go run .」だけではREADMEにあるプロジェクト初期化、依存導入、アプリ実装の手順を省略しているため、投稿記載の3ステップはそのままでは完結した導入手順ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2133694980992451002"]
fetched_at: "2026-12-24T23:47:30.379871+00:00"
---

# Fiber

## 出来ること

- GoでHTTP Webアプリケーションやマイクロサービスを構築するフレームワーク。READMEはルーティング、静的ファイル配信、APIエンドポイント、ミドルウェア、テンプレートエンジン、WebSocket、Server-Sent Eventsなどを機能として挙げている。性能・低メモリ使用量はREADMEの説明であり、ここでは独立に測定していない。

## 目的・背景

- Express.jsに着想を得ており、READMEではExpressの使いやすさとGoの性能を組み合わせ、Node.jsからGoへ移る開発者がWebアプリやマイクロサービスを始めやすくすることを目的として説明している。

## 依存関係

- 公式READMEのQuickstart例はGo Modulesと `github.com/gofiber/fiber/v3` を利用する。READMEはFiberの基盤としてFasthttpを挙げている。

## 実行条件

- 公式READMEによるとGo 1.26以上が必要。README記載の例はFiber v3パッケージをimportするGoプログラムで、`:3000` でHTTPサーバーを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順に従い、プロジェクト用ディレクトリで `go mod init github.com/your/repo`、続けて `go get -u github.com/gofiber/fiber/v3` を実行する。`fiber.New()` でアプリを作り、`app.Get("/", ...)` でルートを定義し、`app.Listen(":3000")` で起動するQuickstart例が掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
