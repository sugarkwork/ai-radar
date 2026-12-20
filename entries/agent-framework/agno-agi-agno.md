---
name: "Agno"
genre: "agent-framework"
url: "https://github.com/agno-agi/agno"
repo: "agno-agi/agno"
stars: 43560
forks: 6483
open_issues: 2156
size_kb: 352946
language: "Python"
created: "2022-05-04"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134666382726033800"]
fetched_at: "2026-12-20T21:31:39.836322+00:00"
---

# Agno

## 出来ること

- Pythonでエージェント、チーム、ワークフローを構築し、モデルやツール、ナレッジベースを接続できる。AgentOSはAPI、MCP、Slackとの接続を案内している。Control Planeでは会話、トレース、承認を確認できる。

## 目的・背景

- 公式READMEは、GitHubやSlackなどの情報源を監視し、目標に応じてエージェントに作業を割り当てる基盤としてAgnoを説明している。

## 依存関係

- READMEのRender向けセットアップ例ではAgentOS、PostgreSQL、モデルの認証情報を使用する。その他の依存パッケージは添付READMEに記載なし。

## 実行条件

- READMEでは自分のクラウドでの実行を案内している。ローカル設定例ではモデルの認証情報を.envに追加する。OSと必要バージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、コーディングエージェントにagno-agi/agentos-renderをagent-platformというフォルダーへ複製させ、その中で.agents/skills/のsetup-platformを実行させる。求められたら.envにモデルの認証情報を追加し、Super Agentがメッセージに応答することを確認する。

## 変更履歴

- 2026-12-20: 初回登録
