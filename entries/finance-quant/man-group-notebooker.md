---
name: "Notebooker"
genre: "finance-quant"
url: "https://github.com/man-group/notebooker"
flags: ["unverified"]
risk_notes: "READMEには依存ソフトウェアのバージョンや詳細な導入条件の記載がない。対応OSの記述は作者のテスト報告。金融予測の精度や取引収益についての根拠は記載されていない。"
repo: "man-group/notebooker"
stars: 942
forks: 94
open_issues: 42
size_kb: 3036
language: "Python"
created: "2020-02-28"
updated: "2026-09-13"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:35:04.551585+00:00"
---

# Notebooker

## 出来ること

- GitにコミットされたJupyter Notebookをパラメータ付きで実行し、スケジュール管理できるWebアプリ。Web画面またはコマンドラインから実行し、結果をMongoDBに保存して検索できる。出力は静的HTMLとして閲覧できる。

## 目的・背景

- 対話的に作成したNotebookを、繰り返し実行できるWebベースのレポートとして運用するための仕組み。定量研究の分析結果を定期的に生成・閲覧する用途に適する。

## 依存関係

- READMEではJupyter Notebook、Git、MongoDBを利用する構成が説明されている。例の起動にはDocker Composeを使用する。Jupytext、papermill、nbconvert、Fomantic-UIが関連プロジェクトとして挙げられている。各バージョンはREADMEでは不明。

## 実行条件

- 作者はLinux、Windows 10、OS Xでテストしたと記載している。Webアプリのテスト環境はGoogle Chrome。詳細なインストール手順は公式ドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内のdockerディレクトリへ移動し、`docker-compose up` を実行する。READMEによると、サンプルテンプレートを含むNotebookerが起動する。公開先のアドレスは提供されたREADMEでは省略されている。

## 変更履歴

- 2026-12-25: 初回登録
