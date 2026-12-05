---
name: "Claude Usage Widget For Windows Taskbar"
genre: "other"
url: "https://github.com/AbdoSarmini/claude-usage-widget-for-windows-taskbar"
repo: "AbdoSarmini/claude-usage-widget-for-windows-taskbar"
license: "MIT"
stars: 58
language: "Rust"
created: "2026-11-11"
updated: "2026-11-17"
forks: 9
open_issues: 1
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 311
archived: false
flags: ["unverified"]
risk_notes: "README記載のメモリ使用量、CPU使用量、表示動作、プライバシーに関する記述は作者の説明で、独立検証していない。実行にはWindows 11と、Claudeサブスクリプションでサインイン済みのClaude Codeが必要。APIキーおよびClaudeデスクトップアプリ／claude.ai単独には対応しない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2120724515026337797"]
fetched_at: "2026-12-05T09:39:53.633436+00:00"
---

# Claude Usage Widget For Windows Taskbar

## 出来ること

- READMEでは、Windows 11のタスクバーにClaude Codeの5時間・週間利用状況を表示し、複数アカウント、表示のカスタマイズ、利用状況の詳細表示、任意の更新確認を利用できると説明されている。色は使用率75%超でオレンジ、95%超で赤に変わるとの説明。これらは作者の記述で、独立検証されていない。

## 目的・背景

- Claude Codeの利用状況をWindows 11のタスクバーで確認するための、Anthropic非公式コミュニティプロジェクト。

## 依存関係

- README記載の実行要件はWindows 11、Claudeサブスクリプション（Pro、Max、Team、Enterprise）でサインイン済みのClaude Code。APIキーやClaudeデスクトップアプリ／claude.ai単独は非対応。ソースからビルドする場合はRust（MSVCツールチェーン）とWindows SDKが必要。

## 実行条件

- READMEでは、`claude`を一度実行してサインインしておけば、Claude Codeを起動したままにする必要はないと説明されている。ウィジェットはメインタスクバーのみ対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) Releasesから`ClaudeUsageWidget.exe`をダウンロードし、`%LOCALAPPDATA%\Programs\ClaudeUsageWidget\`など恒久的に置く。2) exeをダブルクリックする。3) 右クリックメニューで「Start with Windows」を有効にする。複数アカウントは別の設定フォルダーを用意し、右クリック→Accounts→Add accountから選ぶ。ソースからビルドする場合はREADME記載のリポジトリをcloneし、`cargo build --release`を実行する。

## 変更履歴

- 2026-12-05: 初回登録
