---
name: "MulmoTerminal"
genre: "coding-agent"
url: "https://github.com/receptron/mulmoterminal"
repo: "receptron/mulmoterminal"
license: "MIT"
stars: 301
language: "TypeScript"
created: "2026-06-14"
updated: "2026-12-25"
forks: 33
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 123569
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136423711637160032"]
fetched_at: "2026-12-25T23:35:14.153662+00:00"
---

# MulmoTerminal

## 出来ること

- Claude Codeを既定として、Codex、Antigravity、Grok、Muse、GitHub Copilot CLI、Cursor CLIを含む複数のコーディングエージェントCLIをブラウザー上のグリッドで並行実行する。各セッションはPTYとして表示され、作業中・完了・入力待ちなどの状態を色で示す。READMEは、tmuxによるセッション継続、git worktreeでの作業分離、スマートフォンへのWeb Push、Canvasパネル、差分表示やPR操作なども機能として説明している。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- 複数エージェントを同時に走らせた際、どのセッションが入力や許可を待っているかを見落としやすい問題に対し、一覧画面で状態を把握して対応するためのワークスペースとして説明されている。

## 依存関係

- READMEの起動要件としてNode.js 24.15以上を記載。既定ではClaude Code CLIがPATH上にあり、ログイン済みであることが必要。別の既定エージェントを指定した場合は、そのCLIを起動時に確認するとしている。

## 実行条件

- README記載の起動例は `npx mulmoterminal@latest`。Node.js 24.15以上が必要で、既定のClaude Code CLIまたは指定したエージェントCLIを利用する。READMEによれば、tmuxがある場合はセッションの再起動後の継続に使用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24.15以上と、利用するエージェントCLIを準備する。既定のClaude Codeを使う場合はCLIをPATH上に置き、ログインしておく。
2. `npx mulmoterminal@latest` を実行する。
3. ブラウザーでグリッドを開き、セッションを並行して管理する。READMEには `npx mulmoterminal@latest init` で不足している要件を報告する手順も記載されている。

## 変更履歴

- 2026-12-25: 初回登録
