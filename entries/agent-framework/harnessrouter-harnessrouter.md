---
name: "HarnessRouter"
genre: "agent-framework"
url: "https://github.com/HarnessRouter/harnessrouter"
repo: "HarnessRouter/harnessrouter"
license: "Apache-2.0"
stars: 4425
language: "Python"
created: "2026-08-09"
updated: "2026-11-23"
forks: 491
open_issues: 31
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 57070
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマーク説明では、コストと遅延の比較は8つのハーネス・モデル構成の最良値と最悪値で、最適な構成はタスクによって異なるとされている。個別環境での効果は未確認。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/_avichawla/status/2124758790910460337"]
fetched_at: "2026-11-23T12:19:42.558311+00:00"
---

# HarnessRouter

> 出典の確認日時: 2026-11-23 12:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、CodexやClaude Codeなどのハーネスを、単一のAPIを通じてエージェント製品のバックエンドとして利用できる。セッションの継続、進捗のストリーミング、ファイルと成果物、キャンセル、構造化された失敗を扱い、Unified Harness Protocol（UHP）とOpenAI Responses互換APIを提供すると説明されている。

## 目的・背景

- 複数のハーネスを個別に製品へ統合する作業を減らし、共通インターフェースから切り替えられるようにするための基盤。コストや遅延の比較もREADMEに掲載されているが、最良・最悪の構成間の比較であり、最適な構成はタスクによって異なると説明されている。

## 依存関係

- セルフホストCommunity EditionのクイックスタートにはDocker、約4 GBのディスク容量、モデルプロバイダーのAPIキーが必要。READMEは、初回起動時に有効なハーネスCLIをインストールすると説明している。

## 実行条件

- README記載のDocker起動例はコンテナの3000番ポートをホストのループバックアドレスにバインドし、名前付きボリュームにデータを保存する。初回起動後、ログに「[harnessrouter] ready on :3000」と表示されたらコンソールを開く手順。初期パスワードを設定し、プロバイダーのAPIキーを登録して利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、Dockerでコンテナを起動し、ログにready表示が出るまで待機する。コンソールにサインインして初期パスワードを変更し、Bring your own keyからモデルプロバイダーのAPIキーを登録する。その後、Startでエージェントのハーネスとモデルを選び、タスクを実行する。

## 変更履歴

- 2026-12-05: 初回登録
