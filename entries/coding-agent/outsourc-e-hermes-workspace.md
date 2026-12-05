---
name: "Hermes Workspace"
genre: "coding-agent"
url: "https://github.com/outsourc-e/hermes-workspace"
repo: "outsourc-e/hermes-workspace"
license: "MIT"
stars: 6839
language: "JavaScript"
created: "2026-03-16"
updated: "2026-11-05"
forks: 1058
open_issues: 191
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 110484
archived: false
flags: ["unverified"]
risk_notes: "機能や効果の説明はREADMEの記載に基づき、独立した動作確認はしていません。Conductorのダッシュボード連携機能は、利用可能なAPIに依存します。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119487363659538818"]
fetched_at: "2026-11-22T14:07:36.492214+00:00"
---

# Hermes Workspace

> 出典の確認日時: 2026-11-22 14:06 UTC ～ 2026-11-22 14:07 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Hermes Agent用のワークスペースとして、チャット、メモリの閲覧・編集、スキルやMCPの管理、ファイルブラウザー、ターミナル、ダッシュボードを提供するとREADMEに記載されています。複数エージェントの状態やタスクを管理するSwarm Mode、タスクの分解・割り当てを行うConductorも紹介されています。ConductorはダッシュボードのミッションAPIが利用できない場合、Workspace内のSwarm dispatchにフォールバックすると説明されています。

## 目的・背景

- READMEは、Hermes Agentを操作するための統合ワークスペースとして紹介しています。v2はNousResearch/hermes-agentを公式インストーラー経由で導入する「zero-fork」構成で、上流へのフォークを必要としないと説明されています。

## 依存関係

- READMEの要件表示はNode.js 22.0.0以上です。既存のHermes Agentに接続する構成では、到達可能なGatewayと、設定・セッション・スキル・ジョブAPIを提供するhermes dashboardが必要とされています。

## 実行条件

- READMEには、インストール後にGatewayを起動し、ワークスペースでpnpm devを実行する手順があります。既存環境へ接続する場合は.envにHERMES_API_URLとHERMES_DASHBOARD_URLを設定します。GatewayでAPI_SERVER_KEYを有効にしている場合は、同じ値をHERMES_API_TOKENに設定する必要があると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのOne-line installは、`curl -fsSL https://raw.githubusercontent.com/outsourc-e/hermes-workspace/main/install.sh | bash`を実行し、その後`hermes gateway run`と`cd ~/hermes-workspace && pnpm dev`を別々の端末で実行する手順です。既存のHermes Agentを使う場合は、リポジトリをcloneして依存関係をインストールし、.envに接続先を設定して`pnpm dev`を実行します。

## 変更履歴

- 2026-12-05: 初回登録
