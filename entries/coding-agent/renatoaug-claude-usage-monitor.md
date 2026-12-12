---
name: "Clauddy"
genre: "coding-agent"
url: "https://github.com/renatoaug/claude-usage-monitor"
repo: "renatoaug/claude-usage-monitor"
license: "MIT"
stars: 134
language: "Rust"
created: "2026-06-18"
updated: "2026-11-27"
forks: 20
open_issues: 4
commits_30d: 22
commit_cadence: "daily"
commits_90d: 48
size_kb: 32255
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録です。実機での動作および使用率表示の再現性は未確認です。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/RoundtableSpace/status/2121388893392007401"]
fetched_at: "2026-12-12T20:22:42.950959+00:00"
---

# Clauddy

## 出来ること

- ピクセルアートのデスクトップペットとしてClaude Codeのアカウント使用率（セッション・週間）とローカルログのトークン数を表示します。READMEによると、使用状況に応じてペットが動作・睡眠・発火し、CodexとCursorも任意で追跡できます。

## 目的・背景

- Claude Codeの使用状況を、アカウントの実使用率とローカルログのトークン数で確認できるようにするアプリとして紹介されています。

## 依存関係

- Claude Codeのログ（~/.claude/projects）をトークン数の取得に使います。アカウントの実使用率表示にはClaudeへのログインが必要です。起動方法にbunxを使う場合はBunまたはNode.js 18以降が必要です。Rustは開発時のみ必要です。CodexとCursorの追跡は任意です。

## 実行条件

- README記載の対応環境はmacOS（Apple Silicon向けが優先）、Windows x64、Linux x64です。起動方法はmacOSでのインストールスクリプト実行、またはOSを問わないbunx clauddyです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OS共通で Bun または Node.js 18以降を用意し、ターミナルで `bunx clauddy` を実行します。READMEにはmacOS向けに `curl -fsSL https://raw.githubusercontent.com/renatoaug/claude-usage-monitor/main/install.sh | bash` を実行してログイン時に起動するアプリとしてインストールする方法も記載されています。

## 変更履歴

- 2026-12-12: 初回登録
