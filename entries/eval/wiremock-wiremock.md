---
name: "WireMock"
genre: "eval"
url: "https://github.com/wiremock/wiremock"
repo: "wiremock/wiremock"
stars: 7482
forks: 1552
open_issues: 464
size_kb: 54235
language: "Java"
created: "2011-10-09"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 96
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136122980727935039"]
fetched_at: "2026-12-25T05:27:13.462395+00:00"
---

# WireMock

## 出来ること

- URL・ヘッダー・本文のパターンに応じたHTTPレスポンスの定義、リクエスト検証、記録・再生、障害や応答遅延の注入、状態を持つ挙動のシミュレーションが可能。Handlebarsベースのテンプレートでレスポンスを動的に生成できる。

## 目的・背景

- 外部APIの不安定さに左右されにくいテスト・開発環境を作り、未実装のAPIもシミュレートするためのツール。

## 依存関係

- Javaライブラリとして利用可能。スタンドアロンやコンテナでの実行も可能。具体的なJavaの要求バージョンはREADMEに記載なし。

## 実行条件

- ユニットテスト内、独立プロセス、コンテナで実行できる。設定にはJava API、JSONファイル、HTTP経由のJSONを利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ユニットテスト内またはスタンドアロンでの利用形態を選ぶ。2. JSONファイルまたはJava APIでURL等の照合条件とレスポンスを定義する。3. 対象APIの代わりにWireMockへリクエストを送り、リクエスト検証を利用する。詳細な起動コマンドは添付READMEに記載なし。

## 変更履歴

- 2026-12-25: 初回登録
