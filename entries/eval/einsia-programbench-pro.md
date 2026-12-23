---
name: "ProgramBench Pro"
genre: "eval"
url: "https://github.com/Einsia/ProgramBench-Pro"
repo: "Einsia/ProgramBench-Pro"
license: "Apache-2.0"
stars: 20
language: "Python"
created: "2026-11-23"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 13023
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「3,756 episodes」「7モデルが最高設定でも35未満」「Claude Sonnet 5.5が69.1」という個別の結果は、添付READMEの記載だけでは確認できない。READMEが示すのは11モデル・21設定・777件のタスク単位評価と最高スコア69.1。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/EinsiaAI/status/2135382351488364830"]
fetched_at: "2026-12-23T03:21:02.425869+00:00"
---

# ProgramBench Pro

## 出来ること

- 37個のアプリ再構築タスクを使い、コーディングエージェントのGUIアプリ再構築能力を評価する。エージェントは実行中の参照アプリを調べ、ソースコードや機能一覧を見ずに実装する。評価は画面上の動作に加えて、API、CLI、ファイル、永続状態などを含む利用シナリオで行う。

## 目的・背景

- 実アプリに近い利用シナリオを通じて、コーディングエージェントがアプリをどこまで再構築できるか測るベンチマーク。README記載の論文評価は11モデル、21モデル・effort設定で、タスク単位の評価は777件。スコアは各タスクの合格エピソード割合を平均して算出する。

## 依存関係

- タスクはHarbor形式。論文で使われたHarborは0.24.0。実行にはDocker Engine 23以上、最近のDocker Buildx、Docker Compose v2以上が必要。参照アプリや依存物など第三者素材には個別のライセンスが適用される。

## 実行条件

- Linux x86_64、Python 3.12以上、Landlock ABI 1以上が有効なカーネルが必要。エージェント用コンテナには4 vCPU・16 GiBの上限があり、参照アプリと検証コンテナにも追加リソースが必要。評価実行ではモデルAPI接続情報とフロントエンド検証器の設定も必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリルートで対象タスクを選び、まずLandlock要件を確認する。READMEの例ではmicroタスクについて一時作業ディレクトリとTMPDIRを設定し、`bash tasks/terminal-tui-app/micro/environment/build.sh` を実行して参照バンドルを取得・検証し、各イメージをビルドする。モデル評価はHarborを使い、APIホスト許可、CLIバージョン固定、Web検索無効化、検証器の設定を付けて実行する。APIキーの登録や実行確認は本精査では行っていない。

## 変更履歴

- 2026-12-23: 初回登録
