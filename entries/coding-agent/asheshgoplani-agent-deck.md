---
name: "Agent Deck"
genre: "coding-agent"
url: "https://github.com/asheshgoplani/agent-deck"
repo: "asheshgoplani/agent-deck"
stars: 1430
forks: 269
open_issues: 60
size_kb: 281680
language: "Go"
created: "2025-12-03"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "READMEではresearch previewとされ、提供は現状有姿。Web UIのトークン、外部公開設定、SSH接続先、bot tokenなどの環境を利用者が保護する必要がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135150572516888958"]
fetched_at: "2026-12-22T06:32:47.873780+00:00"
---

# Agent Deck

## 出来ること

- Claude Code、Codex、Gemini CLIなど複数のエージェントハーネスを、それぞれ独立したtmuxセッションで起動・一覧管理できます。セッションへの切替、セッション間の作業引き継ぎ、Git worktree・MCPサーバー・skillsのセッション別設定、ブラウザー用Web UIもREADMEに記載されています。

## 目的・背景

- 複数のエージェントハーネスを同じプロジェクトで並行利用し、状態を確認しながら作業を渡すためのツールです。READMEはresearch previewと説明しています。

## 依存関係

- tmuxが必要です。READMEではインストールスクリプトがtmuxの導入を提案するとしています。

## 実行条件

- macOS、Linux、Windows上のWSLに対応するとREADMEに記載されています。WindowsではWSL内で実行します。Go製の単一バイナリで、ターミナルUI、CLI、Web UIを提供します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順: `curl -fsSL https://raw.githubusercontent.com/asheshgoplani/agent-deck/main/install.sh | bash` でインストールし、プロジェクトのディレクトリで `agent-deck launch . -c claude` を実行してClaude Codeのセッションを開始します。続けて `agent-deck` でセッション一覧を開きます。Codexを使う例として `-c codex` も記載されています。

## 変更履歴

- 2026-12-22: 初回登録
