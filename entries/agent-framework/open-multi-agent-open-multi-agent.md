---
name: "OMA (Open Multi-Agent)"
genre: "agent-framework"
url: "https://github.com/open-multi-agent/open-multi-agent"
repo: "open-multi-agent/open-multi-agent"
stars: 7138
forks: 2448
open_issues: 20
size_kb: 33879
language: "TypeScript"
created: "2026-03-31"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 99
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2134705999470907855"]
fetched_at: "2026-12-21T06:07:53.984416+00:00"
---

# OMA (Open Multi-Agent)

## 出来ること

- runAgent()で単一エージェント、runTasks()で明示的なパイプライン、runTeam()で目標から実行時に計画を生成できる。人間の承認前に処理を一時停止でき、永続ストレージ使用時は再起動後も続行可能。モデル入力・ツール呼び出し・結果を記録し、verifyRun()で整合性を確認できる。記録が編集されていないことまでは証明しない。

## 目的・背景

- 自社環境でエージェントを運用し、承認や実行内容の監査を組み込むためのTypeScriptランタイム。READMEによるとOMAのホスト型制御基盤やテレメトリは不要。ガバナンス要件の充足は実行成功と別にgovernanceConclusionで確認する。

## 依存関係

- Node.js 22以上。既存バックエンドには@open-multi-agent/coreを追加する。掲載のOpenAI例にはOPENAI_API_KEYが必要。Anthropic経由でClaudeを利用する場合は@anthropic-ai/sdkも追加する。

## 実行条件

- 本番では保守中のNode.js LTSを推奨。対話型スターターのデモはスクリプト化されたモデル応答を使い、APIキーやモデルへのリクエストは不要。承認画面と通知は利用側アプリが提供する。通信制限は組み込みアダプターに適用され、process・ACPバックエンドは対象外。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以上の環境で `npm create oma-app@latest my-oma` を実行し、対話画面でスターターとランタイムを選択する。既存プロジェクトでは `npm install @open-multi-agent/core` を実行。READMEの例に従いOpenMultiAgentを作成し、createTeam()でチームを定義してrunTeam()に目標を渡す。掲載のOpenAI例ではOPENAI_API_KEYを設定する。

## 変更履歴

- 2026-12-21: 初回登録
