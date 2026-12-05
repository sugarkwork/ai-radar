---
name: "Ruflo"
genre: "agent-framework"
url: "https://github.com/ruvnet/ruflo"
repo: "ruvnet/ruflo"
license: "MIT"
stars: 82251
language: "TypeScript"
created: "2025-06-02"
updated: "2026-11-21"
forks: 9694
open_issues: 566
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 754332
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・手順の記載に基づく。実機での動作や独立した効果測定は未確認。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:35:36.490439+00:00"
---

# Ruflo

> 出典の確認日時: 2026-11-22 13:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、Claude Code向けのエージェント、コマンド、スキル、MCPサーバー、フック等を提供すると説明されている。CLI導入ではプロジェクトにエージェント、フック、メモリ、MCPサーバーを追加する。Codexや他のMCPクライアントからは `npx -y ruflo@latest mcp start` を指定する手順がある。

## 目的・背景

- Claude CodeやCodex向けのagent meta-harnessとして紹介されている。

## 依存関係

- README記載のCLI手順はNode.jsの `npx` を使用する。Claude Codeプラグイン導入にはClaude Code 2.1.287以降が必要とされる。

## 実行条件

- プロジェクトに導入する基本手順は、対象プロジェクトのフォルダーで `npx ruflo@latest init` を実行し、その後Claude Codeを同じフォルダーで起動する。READMEはネイティブWindowsのPowerShell/cmdでは `npx ruflo@latest init wizard` が使えると案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトフォルダーで `npx ruflo@latest init` を実行する。
2. 同じフォルダーでClaude Codeを起動し、実タスクを指示する。
3. エージェントに選択したモジュール、追加したテスト、テストコマンドと結果を報告させ、プロジェクトの差分を確認する。

## 変更履歴

- 2026-12-05: 初回登録
