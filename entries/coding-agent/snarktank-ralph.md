---
name: "Ralph"
genre: "coding-agent"
url: "https://github.com/snarktank/ralph"
repo: "snarktank/ralph"
license: "MIT"
stars: 22378
language: "TypeScript"
created: "2026-01-07"
updated: "2026-02-02"
forks: 2122
open_issues: 76
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4705
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Bober_smart/status/2120244596152111206"]
fetched_at: "2026-11-30T08:53:51.903514+00:00"
---

# Ralph

## 出来ること

- AmpまたはClaude Codeを新しいコンテキストで繰り返し起動し、PRDの未完了ストーリーを実装します。READMEによると、各反復で品質チェックを行い、成功時にコミットし、prd.jsonの完了状態とprogress.txtを更新します。

## 目的・背景

- 小さなユーザーストーリーを順に処理し、反復間の記憶をgit履歴、progress.txt、prd.jsonに保持するAIコーディングエージェントのループです。READMEは、タスクを1コンテキスト内で完了できる大きさに分割することを勧めています。

## 依存関係

- Amp CLIまたはClaude Codeのいずれかをインストールして認証し、jqと対象プロジェクトのgitリポジトリを用意します。

## 実行条件

- README記載の既定値は最大10反復です。Ampを使う場合は ./scripts/ralph/ralph.sh [max_iterations]、Claude Codeを使う場合は ./scripts/ralph/ralph.sh --tool claude [max_iterations] を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、ralph.shとAmp用prompt.mdまたはClaude Code用CLAUDE.mdをプロジェクトのscripts/ralph/にコピーして実行権限を付けます。PRDを作成し、Ralph形式のprd.jsonに変換してから、プロジェクトルートで ./scripts/ralph/ralph.sh [max_iterations] を実行します。

## 変更履歴

- 2026-12-04: 初回登録
