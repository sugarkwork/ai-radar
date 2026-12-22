---
name: "Lean agents for Claude Code"
genre: "coding-agent"
url: "https://github.com/mdalexandre/claude-code-lean-agents"
repo: "mdalexandre/claude-code-lean-agents"
stars: 21
forks: 2
open_issues: 0
size_kb: 502
language: "Python"
created: "2026-10-10"
updated: "2026-11-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 10
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122538023455719442"]
fetched_at: "2026-12-22T13:38:11.877751+00:00"
---

# Lean agents for Claude Code

## 出来ること

- 限定的な実装作業を行う lean-worker と、成果物を基準に照らして読み取り専用で検査する lean-checker を提供する。任意のフックで general-purpose の代わりに利用を促す。作者の環境では開始時の中央値が general-purpose 131.1k、worker 7.4k、checker 7.8k トークンだったと報告されている。削減幅は環境に依存し、独立実測は未実施。

## 目的・背景

- CLAUDE.md、スキル一覧、MCP サーバー情報などの読み込みを制限し、サブエージェントのコンテキスト負荷を抑える。必要なプロジェクト情報は依頼文に含める。

## 依存関係

- Claude Code 2.1.271 以降。autoCompactWindow を使用する場合は 2.1.296 以降。インストーラーは Bash を使用し、Windows では Git Bash または WSL を使う。

## 実行条件

- worker は読み書き・コマンド実行などの許可ツールを使用する。checker は検査対象を編集しない設計。CLAUDE.md を読み込まないため、必要な制約を依頼文に含める。Linux 専用の systemd-run はメモリ制限の例として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `claude --version` でバージョンを確認する。
2. `git clone https://github.com/mdalexandre/claude-code-lean-agents.git` を実行し、`cd claude-code-lean-agents` で移動する。
3. `./install.sh` でユーザー単位に導入する。プロジェクト単位なら対象リポジトリのルートから `./install.sh --project` を実行する。
4. Claude Code の新しいセッションで利用可能なサブエージェントを尋ね、lean-worker と lean-checker が表示されるか確認する。
5. 削除時は `./uninstall.sh` または `./uninstall.sh --project` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
