---
name: "session-triage"
genre: "coding-agent"
url: "https://github.com/chaenmasahiro0425/claude-session-triage"
repo: "chaenmasahiro0425/claude-session-triage"
license: "MIT"
stars: 50
language: "Shell"
created: "2026-10-17"
updated: "2026-10-17"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1178
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2134233080777134419"]
fetched_at: "2026-12-21T23:42:13.497223+00:00"
---

# session-triage

## 出来ること

- READMEによると、セッションの状態を5種類の絵文字で示し、名前を「絵文字【フォルダ】内容」の形に更新します。🔴（要確認）と📤（送信待ち）のセッションは、リンク付きのMarkdown一覧に確認事項をまとめます。23:30以降の実行では✅（完了）のセッションをアーカイブすると説明されています。

## 目的・背景

- READMEは、並行するセッションの状態や利用者の返答待ちをサイドバーで把握しやすくする目的を説明しています。

## 依存関係

- README記載の必要環境はClaudeデスクトップアプリ（MacまたはWindows）のCodeタブと、セッション管理ツール（`mcp__ccd_session_mgmt__*`）です。ターミナル版の`claude`単体では動かないと記載されています。

## 実行条件

- README記載の導入は、リポジトリをcloneして`./scripts/install.sh`を実行する手順です。1回実行するときはCodeタブで「セッションを整理して」と依頼します。15分おきの実行にはアプリのScheduled機能を使います。Windows向けには手動コピーの手順があり、通知機能はmacOSのみとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/chaenmasahiro0425/claude-session-triage.git`、続けて`cd claude-session-triage && ./scripts/install.sh`を実行します。その後、ClaudeデスクトップアプリのCodeタブで「セッションを整理して」と依頼します。

## 変更履歴

- 2026-12-22: 初回登録
