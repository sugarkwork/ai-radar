---
name: "Swamp"
genre: "agent-framework"
url: "https://github.com/swamp-club/swamp"
repo: "swamp-club/swamp"
license: "unknown"
stars: 1041
language: "TypeScript"
created: "2026-01-28"
updated: "2026-12-07"
forks: 83
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 85569
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/akshay_pachaar/status/2129935558189498429"]
fetched_at: "2026-12-07T18:36:13.622312+00:00"
---

# Swamp

## 出来ること

- READMEによると、SwampはCLIで、AIエージェントが問題を再利用可能なbehaviorsに分解し、それらをreview・共有・再実行できるworkflowに接続する。workflowはbehaviorsを順に実行し、依存関係や条件に応じてジョブを実行する。vaultから必要時に認証情報を注入して出力をredactする機能、version付きdatastore、実行記録も説明されている。これらはREADME記載の機能説明であり、独立した実測結果ではない。

## 目的・背景

- READMEは、繰り返し実行する作業を再利用可能なbehaviorとworkflowとして組み立て、エージェント中心の反復的な作業を避けることを目的として説明している。投稿にある「8x fewer tokens」「2x faster」という数値はREADMEでは確認できない。

## 依存関係

- READMEは、Claude Code、Cursor、Codex、OpenCode、Kiroなどのエージェントに対応すると記載している。拡張機能を通じてAPI、データベース、サービスに接続できる。個別workflowで必要となる追加依存関係は、その定義・利用するbehaviorによる。

## 実行条件

- READMEによると、対応OSはmacOSおよびLinux（x86_64、arm64）、Windows（x86_64）。初回利用にはSwamp Clubへのサインインとアカウントが必要で、CLIはローカルで動作する。既存プロジェクトではサインイン後に`swamp repo init`（必要に応じて`--tool cursor`、`opencode`、`codex`）を実行し、リポジトリ内でエージェントを起動する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：macOS/Linuxでは`curl -fsSL https://swamp-club.com/install.sh | sh`、Windows PowerShellでは`irm https://swamp-club.com/install.ps1 | iex`でインストールし、`swamp start`を実行する。ブラウザーでサインインしてworkspaceを選び、自動化したい作業を記述してローカルのAIエージェントを選択する。既存プロジェクトで使う場合は`swamp auth login`、`swamp repo init`（利用するagentに応じて`--tool`を指定）を行い、リポジトリ内でエージェントに作業を指示する。手順はREADMEの記載に基づき、実用性・再現性は未確認。

## 変更履歴

- 2026-12-07: 初回登録
