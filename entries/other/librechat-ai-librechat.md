---
name: "LibreChat"
genre: "other"
url: "https://github.com/LibreChat-AI/LibreChat"
flags: ["unverified"]
risk_notes: "各プロバイダーの利用料金や認証条件は添付READMEでは確認できない。既存のChatGPT等の有料契約を代替できるかは不明。具体的なインストール手順とOS要件も添付範囲では未確認。"
repo: "LibreChat-AI/LibreChat"
stars: 48413
forks: 9990
open_issues: 1040
size_kb: 373311
language: "TypeScript"
created: "2023-02-12"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/charliejhills/status/2120851537505440070"]
fetched_at: "2026-12-20T23:41:16.476932+00:00"
---

# LibreChat

## 出来ること

- OpenAI、Anthropic、Google、Azure OpenAI、AWS Bedrock、Vertex AIなどを選択できる。OpenAI互換APIのカスタムエンドポイントやOllamaにも対応。会話途中のモデル切り替え、ファイルを使った対話、MCPツール連携を提供する。

## 目的・背景

- 複数のモデルやプロバイダーを一つのチャット画面で扱うためのオープンソースUI。モデルごとの機能は接続先に依存する。

## 依存関係

- 外部AIプロバイダーまたは対応するローカルモデルサーバーに接続する。コード実行機能にはClickHouse/code-interpreterを利用するとREADMEに記載されている。必須の依存パッケージ一覧は添付範囲にない。

## 実行条件

- READMEにはRailwayとSealosのデプロイ先が掲載されている。接続先ごとの認証要件、最低システム要件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Deploy on Railway」または「Deploy on Sealos」から公式掲載のデプロイ先を開く。利用するモデルに応じて公式READMEのAI Model Selectionから対応プロバイダーやCustom Endpointsの設定資料を参照する。詳細な設定手順は添付READMEに含まれていない。

## 変更履歴

- 2026-12-20: 初回登録
