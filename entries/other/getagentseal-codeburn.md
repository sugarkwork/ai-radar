---
name: "CodeBurn"
genre: "other"
url: "https://github.com/getagentseal/codeburn"
repo: "getagentseal/codeburn"
license: "MIT"
stars: 11883
language: "TypeScript"
created: "2026-04-13"
updated: "2026-11-20"
forks: 912
open_issues: 35
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 67832
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119622427844247722"]
fetched_at: "2026-11-22T16:38:17.506624+00:00"
---

# CodeBurn

> 出典の確認日時: 2026-11-22 16:37 UTC ～ 2026-11-22 16:38 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ローカルのセッションファイルからトークンやモデル呼び出しを読み取り、支出をツール・モデル・プロジェクト・タスク別に表示する。デスクトップ、ターミナル、ブラウザーでの表示に加え、期間比較、セッションやターン単位の内訳、プルリクエストに紐づく支出表示を案内している。`codeburn optimize` はセッションと設定を確認して改善候補とスキャン期間に対する節約見積もりを提示し、設定変更は適用前の確認とバックアップ、取り消し手順があるとREADMEに記載。プラン利用量・クォータの表示や、Claude Code用の任意設定の支出ガードも案内されている。これらの効果はREADMEの説明であり、独立した実測結果ではない。

## 目的・背景

- 請求額の月次合計だけではプロジェクト、モデル、タスク別の内訳や無駄を把握しにくいという課題に対して、各コーディングツールが保存するセッション記録を集計するツールとして説明されている。

## 依存関係

- READMEに記載されたCLI実行条件はNode.js 22.15以上。npm、Homebrew、macOS・Windows・Linux向け配布経路も案内されている。

## 実行条件

- README記載の最短起動方法は `npx codeburn`。アカウント登録は不要とされ、利用中のツールがローカルに書き込むセッションファイルを参照する。継続利用は `npm install -g codeburn` または `brew install codeburn`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.15以上の環境で `npx codeburn` を実行する。期間は矢印キーで切り替え、`p` でツール表示を切り替え、`q` で終了する。最適化候補の表示は `codeburn optimize`、設定を適用する場合は `codeburn optimize --apply`、直近変更の取り消しは `codeburn act undo --last`。READMEでは適用前に変更内容を表示し、ファイルをバックアップすると説明している。

## 変更履歴

- 2026-12-05: 初回登録
