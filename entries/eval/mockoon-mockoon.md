---
name: "Mockoon"
genre: "eval"
url: "https://github.com/mockoon/mockoon"
repo: "mockoon/mockoon"
stars: 8521
forks: 498
open_issues: 26
size_kb: 48598
language: "TypeScript"
created: "2017-07-17"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 36
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136122980727935039"]
fetched_at: "2026-12-25T05:27:18.325976+00:00"
---

# Mockoon

## 出来ること

- ローカルでモックAPIを設計・実行できる。HTTPメソッド、ステータス、ヘッダー、パス、JSONテンプレートを設定でき、OpenAPI互換、リクエスト記録、プロキシ転送、HTTPSにも対応する。

## 目的・背景

- 外部APIへの依存を減らし、予測可能な応答やエラー、遅延を使ったテスト環境を用意する。READMEでは外部サービスの利用制限や可用性への依存を減らす用途を説明している。

## 依存関係

- デスクトップ版とCLIが提供される。CLIはnpmパッケージまたは公式Dockerイメージとして配布される。詳細な実行時依存関係は添付READMEに記載なし。

## 実行条件

- デスクトップ版の配布先としてmacOS、Windows、Linuxが記載されている。CLIはヘッドレス環境やCIで利用できる。基本のローカル利用はアカウントやリモート展開を必要としない。チーム向けのMockoon Proは別製品。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版を公式リリースから入手し、ローカルのモックサーバーを作成する。ルートのHTTPメソッド、パス、応答ステータスなどを設定して起動し、テスト対象の接続先をローカルサーバーに向ける。

## 変更履歴

- 2026-12-25: 初回登録
