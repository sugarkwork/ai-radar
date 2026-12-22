---
name: "Temporal"
genre: "agent-framework"
url: "https://github.com/temporalio/temporal"
repo: "temporalio/temporal"
stars: 25195
forks: 2231
open_issues: 1115
size_kb: 190624
language: "Go"
created: "2019-10-16"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:29:42.259268+00:00"
---

# Temporal

## 出来ること

- Temporal ServerはWorkflowと呼ばれるアプリケーションの処理単位を実行する。公式READMEによると、一時的な障害を自動処理し、失敗した操作を再試行する。CLIで名前空間やWorkflowの一覧を確認できる。

## 目的・背景

- 障害に強い処理実行をアプリケーションに組み込むためのサーバー。Temporal Technologiesが開発し、UberのCadenceから派生した。

## 依存関係

- READMEの起動例ではHomebrewでTemporal CLIを導入する。CLIは依存関係を伴う事前構築済みのサーバーを起動する。サーバーの個別依存パッケージはREADMEに列挙されていない。

## 実行条件

- ローカル起動例はHomebrewを利用できる環境向け。Workflow、Activity、Workerの実装には対応言語のSDKを使う。READMEにはGoとJavaのサンプルへのリンクがある。ライセンスはMIT。OSごとの要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `brew install temporal` でCLIを導入する。
2. `temporal server start-dev` でローカルサーバーを起動する。
3. 別の端末で `temporal operator namespace list` と `temporal workflow list` を実行する。
4. サンプルを試す場合は公式READMEからGoまたはJavaのサンプルを参照する。

## 変更履歴

- 2026-12-22: 初回登録
