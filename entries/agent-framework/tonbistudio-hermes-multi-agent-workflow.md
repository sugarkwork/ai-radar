---
name: "Hermes Multi-Agent Workflow"
genre: "agent-framework"
url: "https://github.com/tonbistudio/hermes-multi-agent-workflow"
repo: "tonbistudio/hermes-multi-agent-workflow"
license: "MIT"
stars: 518
language: "Python"
created: "2026-05-29"
updated: "2026-10-26"
forks: 112
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 39
archived: false
flags: ["unverified"]
risk_notes: "本番運用にはHermes環境、profiles、認証、scoutsの設定が必要。テンプレートの運用効果や各環境での再現性は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136673388483530923"]
fetched_at: "2026-12-26T07:02:43.738615+00:00"
---

# Hermes Multi-Agent Workflow

## 出来ること

- HermesのKanban board上で、複数のエージェントが情報源からの検出、重複排除、評価、並列調査、振り分け、人間の承認を経て、処理と納品へ進むトリアージ・パイプラインの雛形を提供する。

## 目的・背景

- 同梱例を読み、自分の分野に合わせてパイプラインを組み替えるためのテンプレート。ドメイン固有の設定は主にtriage.yamlにまとめ、処理段階の形は共通化している。

## 依存関係

- READMEではQuickstartのPython依存としてPyYAMLのみを挙げている。本番運用にはHermesのインストール、profiles、認証、scoutsの設定が必要とされる。

## 実行条件

- README記載の初期確認は、requirements.txtから依存をインストールし、設定検証とテスト、scaffold表示を実行する手順。本番稼働の前にdocs/07-runbook.mdに従ったHermes環境等の設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart: `pip install -r requirements.txt`、`python -m cli.triage validate`、`python -m unittest discover -s tests`、`python -m cli.triage scaffold`。ドメイン適応ではtriage.yaml、paths/のテンプレート、skills/templates/を編集し、設定を検証してからrunbookに進む。

## 変更履歴

- 2026-12-26: 初回登録
