---
name: "Future AGI"
genre: "eval"
url: "https://github.com/future-agi/future-agi"
repo: "future-agi/future-agi"
license: "Apache-2.0"
stars: 6398
language: "Python"
created: "2026-04-23"
updated: "2026-12-26"
forks: 798
open_issues: 1154
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1392646
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2136912431771418895"]
fetched_at: "2026-12-26T20:38:11.042615+00:00"
---

# Future AGI

## 出来ること

- READMEでは、エージェントの実行トレース、評価、シミュレーション、プロンプト最適化、ゲートウェイとガードレールを提供すると説明している。トレースやデータセットを共有して各機能を組み合わせる構成も記載されている。

## 目的・背景

- READMEは、実行結果の評価や修正のテストをエージェントの改善ループに組み込み、失敗を修正する変更を本番適用前に検証することを目的として説明している。これはREADMEの機能説明であり、独立した効果検証ではない。

## 依存関係

- READMEの例では、SDK利用にPythonパッケージ fi-instrumentation-otel、traceai-openai、openai をインストールする。セルフホストではDockerを使う。

## 実行条件

- セルフホスト手順はDocker Compose v2.24以上、Dockerに2 vCPUと4 GBを要求するとREADMEに記載。初回起動時にはイメージ取得とデータベースマイグレーションを行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホストの場合、公式リポジトリをcloneしてディレクトリへ移動し、Linux/macOSでは ./bin/install、Windows PowerShellでは .\bin\install.ps1 を実行する。初期管理者アカウントを設定し、起動後にAPIキーとシークレットキーを取得する。SDK利用例では必要な環境変数を設定し、アプリを fi-instrument python app.py で起動する。

## 変更履歴

- 2026-12-26: 初回登録
