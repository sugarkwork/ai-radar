---
name: "Nimbalyst"
genre: "coding-agent"
url: "https://github.com/nimbalyst/nimbalyst"
repo: "nimbalyst/nimbalyst"
stars: 2242
forks: 375
open_issues: 796
size_kb: 103406
language: "TypeScript"
created: "2025-10-30"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136423711637160032"]
fetched_at: "2026-12-25T23:35:21.669623+00:00"
---

# Nimbalyst

## 出来ること

- READMEによると、エージェントの作業をMarkdown、モックアップ、Mermaid、Excalidraw、CSV、データモデル、コードの各エディターで確認・編集できる。提案差分の承認・却下、複数セッションの管理と並列実行、タスク追跡、Git操作、MCP接続にも対応すると説明されている。

## 目的・背景

- 人とコーディングエージェントが同じファイルを扱い、セッション、作業ツリー、タスク、文書、図、コードを一つのワークスペースで管理することを目的としている。

## 依存関係

- ソースからビルドする場合は、TypeScript／Electronのモノレポで、pnpmワークスペースを使用する。READMEはNode 24とcorepackを案内している。

## 実行条件

- README記載のデスクトップ配布対象はmacOS 13以降（Apple Silicon／Intel）、Windows 10以降、Debian・Ubuntu系Linux、およびLinux向けAppImage。macOS 12向けは0.84.2が最終対応版とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから起動する場合、Node 24でcorepackを有効化し、`pnpm install`を実行する。その後 `cd packages/electron`、`pnpm run dev` の順に実行する。

## 変更履歴

- 2026-12-25: 初回登録
