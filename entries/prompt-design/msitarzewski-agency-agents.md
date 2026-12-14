---
name: "Agency Agents"
genre: "prompt-design"
url: "https://github.com/msitarzewski/agency-agents"
repo: "msitarzewski/agency-agents"
license: "MIT"
stars: 175179
language: "Shell"
created: "2025-10-13"
updated: "2026-12-03"
forks: 28661
open_issues: 307
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 100
size_kb: 5396
archived: false
flags: ["unverified"]
risk_notes: "投稿の「140以上の役割」「回答品質が高い」という主張は、添付READMEでは確認できない。投稿にあるClaude CodeやCursorへ説明文を貼り付ける手順もREADMEの記載とは一致を確認できず、再現性は未確認。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/haoge6699/status/2131867438988025955"]
fetched_at: "2026-12-14T05:36:50.563968+00:00"
---

# Agency Agents

## 出来ること

- 専門分野や役割ごとのAIエージェント定義を参照し、必要なものを選んで使ったり、コピーして調整したりできる。READMEにはClaude Codeなど複数ツール向けのインストール手段が記載されている。

## 目的・背景

- READMEでは、専門知識、個別の人格・コミュニケーションスタイル、ワークフローや成果物を含むエージェント定義のコレクションとして紹介されている。これらの品質や実用性はREADME上の説明であり、独立検証ではない。

## 依存関係

- 添付READMEから、リポジトリの全機能に必要な依存関係は特定できない。READMEにはClaude Code向けのシェルスクリプトによるインストール手順がある。

## 実行条件

- READMEに記載されたClaude Code向け手順は、リポジトリ内でスクリプトを実行する方法と、エージェント定義ファイルを手動コピーする方法。投稿者が述べるCursorでの手順は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code向け手順では、リポジトリを用意して `./scripts/install.sh --tool claude-code` を実行する。手動で一部門だけ使う場合は、例として `cp engineering/*.md ~/.claude/agents/` が示されている。その後、Claude Codeのセッションで使いたいエージェントを指定する。これらの手順の実機動作は未確認。

## 変更履歴

- 2026-12-14: 初回登録
