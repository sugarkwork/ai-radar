---
name: "Agentic Design"
genre: "coding-agent"
url: "https://github.com/Hyper-AI-Lab/agentic-design"
repo: "Hyper-AI-Lab/agentic-design"
license: "Apache-2.0"
stars: 5
language: "JavaScript"
created: "2026-07-18"
updated: "2026-07-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 91
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順の独立した実用性や再現性は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138882772701708609"]
fetched_at: "2027-01-01T18:30:39.918976+00:00"
---

# Agentic Design

## 出来ること

- 新規UI、再設計、大規模なフロントエンド変更向けのデザイン手順をコーディングエージェントに提供する。独立したUI監査用スキルと、UIパターン検出やDESIGN.mdの作成・検査などを行う補助スクリプトも含む。

## 目的・背景

- READMEでは、流行の既定値を集めるのではなく、製品や利用者の調査からデザイン方針を定め、既存スタックで実装し、描画結果を確認して改善するプロセスを提供すると説明している。

## 依存関係

- 導入にはNode.js 22.20以上が必要。導入済みスキルにランタイム依存関係はない。補助スクリプトの利用にはリポジトリのクローンまたはNode.jsからのスクリプト実行が必要で、READMEの例ではnpm ci後に実行する。

## 実行条件

- Cursor、Claude Code、Codex、Windsurf、AntigravityなどAgent Skills対応ツールで利用できるとREADMEに記載。開発者向けチェックではConda環境とnpm ciを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.20以上の環境で `npx --yes skills@1.5.19 add Hyper-AI-Lab/agentic-design --copy` を実行し、対象エージェントと導入するスキルを選ぶ。

## 変更履歴

- 2027-01-01: 初回登録
