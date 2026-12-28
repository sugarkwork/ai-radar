---
name: "pi-task"
genre: "coding-agent"
url: "https://github.com/mjasnikovs/pi-task"
repo: "mjasnikovs/pi-task"
license: "AGPL-3.0"
stars: 151
language: "TypeScript"
created: "2026-06-02"
updated: "2026-10-24"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 85
size_kb: 15861
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2125122377369432463"]
fetched_at: "2026-12-28T00:21:59.473698+00:00"
---

# pi-task

## 出来ること

- Piで要求を5段階の固定パイプライン（refine、research、grill、compose、critique）に通し、主セッションで実行するための仕様を作成する。各フェーズの内容を `.pi-tasks/TASK_NNNN.md` に保存し、クラッシュや再起動後に `/task-resume` で再開できる。READMEは並列の子エージェントによる調査、ツールの主張の検証、`/task-plan`、`/task-auto` なども説明している。これらはREADMEに記載された機能であり、独立した実機検証ではない。

## 目的・背景

- READMEの説明では、ローカルモデルが複雑な変更の計画時に文脈を飛ばしたり、APIを誤って想定したりする問題に対し、単一のプロンプトに任せず、役割を分けた固定手順で要求を整理して仕様化する。効果の説明は作者によるもので、独立評価は確認していない。

## 依存関係

- READMEでは Earendil の `pi` コーディングエージェント（バージョン 0.87 以上）が必要とされている。

## 実行条件

- README記載の導入コマンドは `pi install npm:@mjasnikovs/pi-task`。実行には `pi`（Earendil coding agent）≥ 0.87 が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install npm:@mjasnikovs/pi-task` で導入し、Piのチャットで `/task <依頼内容>` を実行する。例：`/task add rate limiting to the /api/upload endpoint`。計画を先に相談する場合は `/task-plan <依頼内容>`、保存済みタスクの再開は `/task-resume [id]`。

## 変更履歴

- 2026-12-28: 初回登録
