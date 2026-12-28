---
name: "Foreman"
genre: "agent-framework"
url: "https://github.com/thruwire/foreman"
repo: "thruwire/foreman"
license: "MIT"
stars: 871
language: "Python"
created: "2026-09-17"
updated: "2026-10-15"
forks: 73
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 1433
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2131018797427417270"]
fetched_at: "2026-12-28T02:41:51.704876+00:00"
---

# Foreman

## 出来ること

- Foremanは、Codex、OpenCode、Hermes、Deep Agents Codeをワーカーとして実行でき、対応するコーディングエージェントのセッションにも監督機能を接続できます。作業状況、変更差分、テスト結果などを意思決定モデルに渡し、完了度、要件充足、テスト証拠の十分さ、検証や人の介入の必要性などを評価します。

## 目的・背景

- コーディングエージェントの作業ループと、作業を継続的に評価する監督ループを分ける設計です。監督モデルの評価をもとに、Pythonのポリシーが継続、誘導、中止、再試行、検証、完了などを判断します。READMEは有効性が設定したチェック、証拠、しきい値、基盤モデルの品質に依存すると説明しています。

## 依存関係

- READMEではPython asyncioランタイムと意思決定モデルのプロバイダーアダプターを説明しています。ワーカー用バックエンドやCLIの個別インストール条件、依存パッケージのバージョンは、このREADME本文からは特定できません。

## 実行条件

- README記載のワーカー選択例は `FOREMAN_WORKER_BACKEND=opencode foreman run --repo ./my-project --job "Add request retries"` です。Codex App Serverバックエンドでは実行中のターンへのライブ操作が可能で、他のバックエンドでは停止・再試行に制限されると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、ワーカーを選んで `foreman run --repo ./my-project --job "Add request retries"` を実行します。利用可能なバックエンドは `codex`（既定）、`opencode`、`hermes`、`deepagents` と記載されています。

## 変更履歴

- 2026-12-28: 初回登録
