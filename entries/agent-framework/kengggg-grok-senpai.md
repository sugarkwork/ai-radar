---
name: "grok-senpai"
genre: "agent-framework"
url: "https://github.com/kengggg/grok-senpai"
repo: "kengggg/grok-senpai"
stars: 1
forks: 1
open_issues: 3
size_kb: 3127
language: "Shell"
created: "2026-07-18"
updated: "2026-08-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2122628693847634010"]
fetched_at: "2026-12-22T21:04:53.994593+00:00"
---

# grok-senpai

## 出来ること

- READMEによると、Grok Buildを既定のオーケストレーターとして、Claude CodeとCodex CLIのワーカーに作業を割り当てるマルチエージェント用テンプレート。Task Packet、Result Packet、Review Packetを使い、実装後に別モデルのレビューと人間の承認を行う構成を説明している。Grok subagentsによる独立した作業分割にも触れている。これらはREADMEに記された機能・設計の説明で、ここでは実機での動作を独立検証していない。

## 目的・背景

- READMEは、計画・実装・レビューを単独のエージェントに任せると役割が曖昧になるという問題意識を示し、役割分担を明示するテンプレートとして紹介している。非自明な変更は検証、クロスモデルレビュー、人間の承認まで提案段階として扱う設計を説明している。

## 依存関係

- README記載の前提はGrok Build（オーケストレーター）とGit（worktree用）。Claude Code CLIとCodex CLIはそれぞれ任意のワーカーとして記載されている。READMEはClaude CodeとCodex CLIを実験的ホストとしても挙げている。

## 実行条件

- README記載の既定構成ではGrok Buildがホストで、Claude Code CLIとCodex CLIのワーカーは`.grok/orchestration/senpai.sh`経由で起動する。利用にはGitが必要とされる。Claude/Codexのモデル・effort既定値はREADMEに記載されているが、利用可能性や各CLIの環境要件はこの資料だけでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、対象プロジェクト内で`curl -sL https://raw.githubusercontent.com/kengggg/grok-senpai/main/install.sh | bash`を実行して導入し、Grok Buildでプロジェクトを開いて自然言語で目標を伝えるというもの。READMEは、必要に応じてモデルや役割を指定し、最終diffを人間が承認または却下する流れを説明している。記載された手順の実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
