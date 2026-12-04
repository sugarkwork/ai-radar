---
name: "AX"
genre: "agent-framework"
url: "https://github.com/google/ax"
repo: "google/ax"
flags: ["unverified"]
risk_notes: "READMEによると開発中で、安定版リリース前に大きな互換性のない変更が入る可能性があります。"
stars: 15026
forks: 829
open_issues: 86
size_kb: 47316
language: "Go"
created: "2026-03-30"
updated: "2026-12-02"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:46:17.449522+00:00"
---

# AX

## 出来ること

- Task、Workspace、Model、Gatewayのマニフェストでエージェント作業を宣言し、隔離された実行環境の設定、ワークスペースの準備、モデル設定、接続先や認証情報の制御を行う。CLIからタスクの適用、再開、一時停止、状態確認、実行環境への接続ができる。

## 目的・背景

- READMEは、エージェントが状態を蓄積し、厳密な隔離やモデルAPI・ツールサーバーへの接続を必要とするワークロードであると説明しています。AXはKubernetesに似た宣言的な仕組みで、多数の自律エージェントタスクを実行するオーケストレーターとして紹介されています。

## 依存関係

- クラスターで実行する構成ではAgent Substrateを使用します。READMEにはローカル起動の手順と、既存クラスターへのインストール手順があります。

## 実行条件

- ローカルでは `ax local start`、既存クラスターでは `ax install` と `kubectl apply -f examples/workerpool.yaml` を使用する手順が記載されています。タスクには `spec.profile.image`、`spec.profile.ateTemplate.name`、またはWorkspaceから継承されるイメージが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`ax apply -f examples/simple.yaml` でタスクを適用し、`ax resume task simple-task` で実行を開始します。状態確認は `ax get tasks`、一時停止は `ax suspend task simple-task` です。

## 変更履歴

- 2026-12-04: 初回登録
