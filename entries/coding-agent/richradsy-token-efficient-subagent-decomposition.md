---
name: "Token Efficient Subagent Decomposition"
genre: "coding-agent"
url: "https://github.com/RichradsY/token-efficient-subagent-decomposition"
repo: "RichradsY/token-efficient-subagent-decomposition"
license: "MIT"
stars: 7
language: "unknown"
created: "2026-03-21"
updated: "2026-03-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14
archived: false
flags: ["unverified"]
risk_notes: "トークン効率や出力品質への効果はREADMEが説明する設計意図であり、独立した実測結果としては確認していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/jordanalis24q/status/2129954293008711685"]
fetched_at: "2027-01-02T09:59:17.328424+00:00"
---

# Token Efficient Subagent Decomposition

## 出来ること

- Codex向けスキルとして、サブエージェントへの委譲が有効かを判断するルーティング基準、境界の明確なタスクを委譲するチェックリスト、簡潔な引き継ぎテンプレート、低オーバーヘッドの並列作業パターンとアンチパターンを提供する。READMEは、重複した計画や探索、冗長な引き継ぎ、不要な同期を抑える設計意図を説明している。トークン削減や品質維持の効果は独立実測として確認していない。

## 目的・背景

- 多エージェント作業で重複計画・探索や長い引き継ぎにトークンを費やすのを避け、クリティカルパスを主エージェントに残し、調整コストに見合う独立した副作業だけを委譲するためのスキル。READMEによると、トークン効率ベンチマークなどの反復的な作業から運用ルールをまとめたもの。

## 依存関係

- READMEに明記された外部依存関係は確認できない。Codex向けUIメタデータとして `agents/openai.yaml` が含まれる。

## 実行条件

- READMEはCodex向けスキルとして説明している。対応OS、必要なCodexのバージョン、追加依存関係の記載は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法は、GitHubのスキルインストーラーを使うか、リポジトリをcloneして `~/.codex/skills/token-efficient-subagent-decomposition` にコピーすること。呼び出し例は `Use $token-efficient-subagent-decomposition to decide whether delegation is worth it and how to keep subagent handoffs lean.`。READMEはインストールコマンドを公開GitHubリポジトリに対して検証済みと述べているが、ここでは独立実行していない。

## 変更履歴

- 2027-01-02: 初回登録
