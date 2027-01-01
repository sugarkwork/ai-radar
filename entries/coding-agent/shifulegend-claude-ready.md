---
name: "claude-ready"
genre: "coding-agent"
url: "https://github.com/shifulegend/claude-ready"
repo: "shifulegend/claude-ready"
stars: 324
forks: 34
open_issues: 0
size_kb: 4437
language: "Shell"
created: "2026-11-28"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 44
commits_90d: 61
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Ryrenz/status/2137822436385063354"]
fetched_at: "2026-12-31T23:06:38.324574+00:00"
---

# claude-ready

## 出来ること

- 既存リポジトリのマニフェスト、Git状態、Claude設定、テスト・lintコマンド、保護対象パス、MCPサーバーを監査し、利用者が承認した設定をCLAUDE.md、.claude/rules、.claude/settings.jsonに反映する手順を提供します。機能説明はREADMEの記述に基づきます。

## 目的・背景

- READMEは、Claude Codeがリポジトリ固有のテスト手順や規約を把握し、機密パスを避けるための設定を用意するツールとして説明しています。効果に関する説明は作者の記述であり、独立した実測結果は確認していません。

## 依存関係

- README記載の要件はClaude Code CLI、Git、Bash、コマンドフック用のjqです。

## 実行条件

- READMEでは、リポジトリをcloneしてscripts/install.shを実行する手順を案内しています。グローバル、対象リポジトリ、symlinkの各スコープがあり、--dry-runで書き込み前の変更確認ができます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのInstall手順に従ってcloneし、bash scripts/install.sh --global、--repo <対象リポジトリのパス>、または--symlink <対象リポジトリのパス>で導入します。必要に応じて--dry-runを付けます。
2. 対象リポジトリ内でClaude Codeを起動し、/claude-readyを実行します。
3. 読み取り専用の初回監査結果を確認し、質問への回答で設定を承認・調整します。
4. README記載の確認手順として/context allと/doctor prompt-auditを実行します。

## 変更履歴

- 2027-01-01: 初回登録
