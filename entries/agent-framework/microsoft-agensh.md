---
name: "Agensh"
genre: "agent-framework"
url: "https://github.com/microsoft/Agensh"
flags: ["unverified"]
risk_notes: "性能値は作者による実験報告。導入時の必要資源、認証設定、詳細な依存バージョンは添付READMEでは確認できない。"
repo: "microsoft/Agensh"
stars: 1768
forks: 207
open_issues: 17
size_kb: 38992
language: "Python"
created: "2026-08-27"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Ryrenz/status/2134675195193368814"]
fetched_at: "2026-12-21T00:23:09.113118+00:00"
---

# Agensh

## 出来ること

- 複数エージェントがサブタスクを発見・取得し、結果の検証と進捗の統合を非同期で行う。Copilot、Codex、Claude Code、Piを単一エージェントのバックエンドとしてサポートする。作者は最大1,024エージェントでの実験を報告している。

## 目的・背景

- 中央オーケストレーターを置かず、共有ワークスペースとメッセージ、共有コンテキストを通じて協調する仕組み。作者はProgramBenchの難しい5タスクで、GPT-5.6-solの平均テスト通過率が1エージェントで19.31%、128エージェントで28.78%になったと報告している。

## 依存関係

- 共有ワークスペースにGitea、メッセージングにMattermostを使用。共有コンテキスト機構はDeLMから適用されている。バックエンドとしてCopilot、Codex、Claude Code、Piが挙げられている。

## 実行条件

- READMEには詳細なインストール要件の記載がない。実験条件はモデルと実験版によって異なり、Agensh 1.5の比較では1エージェント96時間と16エージェント6時間を使用。コードのライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEからREPRODUCE.mdを開き、Agensh 1.5のProgramBenchまたはDeepSWE-Hardの再現ガイドを参照する。構成を確認する場合はcore/README.md、skills/README.md、tasks/README.mdを参照する。具体的な起動コマンドは添付READMEに記載されていない。

## 変更履歴

- 2026-12-21: 初回登録
