---
name: "Codex Agents/Subagents Library"
genre: "coding-agent"
url: "https://github.com/proflead/codex-agents-library"
repo: "proflead/codex-agents-library"
license: "MIT"
stars: 75
language: "Shell"
created: "2026-06-29"
updated: "2026-07-29"
forks: 10
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3548
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134576540054687844"]
fetched_at: "2026-12-21T03:57:24.358944+00:00"
---

# Codex Agents/Subagents Library

## 出来ること

- READMEによると、ソフトウェア開発、レビュー、計画、デザイン、DevOps、デバッグ、Bufferのコンテンツ運用向けに、36種類のプロジェクト単位のカスタムサブエージェントを提供する。オーケストレーション、各言語の開発、テスト、セキュリティ監査などの役割が掲載されている。

## 目的・背景

- Codexで専門役割のサブエージェントを使い、複雑なソフトウェア作業を分担するためのエージェント設定集。

## 依存関係

- READMEにはCodexのインストールと認証が必要とある。その他の依存関係はREADMEで確認できない。

## 実行条件

- README記載の手順は、リポジトリをプロジェクトルートとして開き、そのフォルダからCodexを起動すること。サブエージェントは明示的に依頼した場合に起動すると説明されている。プロジェクト設定では直接の子エージェント起動が有効で、max_depth=1、max_threads=6。実機での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codexをインストールして認証する。2. リポジトリをクローンするか、プロジェクトルートとして開く。3. そのフォルダからCodexを起動する。4. `Spawn python_expert to refactor this parser with type hints and pytest coverage.` のように、使いたいサブエージェントを明示して依頼する。これはREADMEに掲載された手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-21: 初回登録
