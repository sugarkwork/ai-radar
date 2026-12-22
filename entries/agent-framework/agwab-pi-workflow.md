---
name: "pi-workflow"
genre: "agent-framework"
url: "https://github.com/AgwaB/pi-workflow"
repo: "AgwaB/pi-workflow"
stars: 393
forks: 16
open_issues: 4
size_kb: 16800
language: "JavaScript"
created: "2026-06-07"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122585580005441725"]
fetched_at: "2026-12-22T16:17:02.168669+00:00"
---

# pi-workflow

## 出来ること

- Piで名前付きの複数段階ワークフローを実行する拡張。READMEでは、research、code review、仕様適合チェック、影響レビュー、プロジェクト固有の定型作業を例に挙げている。ワークフローの選択と自然言語でのタスク指定、または `/workflow run`、`/workflow dynamic`、`/workflow auto` での起動に対応すると説明されている。実行プロファイル、Goal、ワークフロー作成支援についてもREADMEに記載がある。

## 目的・背景

- READMEによると、ワークフローを再利用可能な工程として定義し、Piのサブエージェントに作業を割り当てて、段階間で結果を渡し、実行記録を確認・停止・再開できるようにする。

## 依存関係

- READMEでは `@agwab/pi-subagent` を基盤としていると説明されている。

## 実行条件

- README記載の要件はNode.js 22.19.0以上、macOSまたはLinux。ネイティブWindowsは非対応で、WSL2を使用するよう案内されている。GoalのコマンドチェックにはmacOSのSeatbelt sandboxが必要との記載もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `pi install npm:@agwab/pi-workflow` を実行し、Piを再読み込みする。例として、Piに自然言語でworkflow名とタスクを伝える方法、または `/workflow run deep-research "Research this repository and summarize the architecture tradeoffs."` のようなスラッシュコマンドが示されている。更新は `pi update npm:@agwab/pi-workflow`。

## 変更履歴

- 2026-12-22: 初回登録
