---
name: "TypeSafe Agent Skills"
genre: "agent-framework"
url: "https://github.com/typesafe-ai/skills"
repo: "typesafe-ai/skills"
license: "MIT"
stars: 2961
language: "unknown"
created: "2026-08-24"
updated: "2026-12-31"
forks: 194
open_issues: 19
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 11
archived: false
flags: ["unverified"]
risk_notes: "README does not document trading-specific use, bot behavior, or trading performance. Treat it as a general TypeSafe integration skill; relevance to the trading examples in the source post is unconfirmed."
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/thegreatest_sv/status/2126020914869334173"]
fetched_at: "2027-01-01T01:54:56.713375+00:00"
---

# TypeSafe Agent Skills

## 出来ること

- TypeSafeを使うエージェント統合の設計を支援するスキル。READMEは、状態と質問の設計、リクエスト構成、実行時のプロービング、現行ドキュメントへの案内を用途として挙げている。

## 目的・背景

- System Oneモデルから型付きの判断と確率を扱うTypeSafeを使い、エージェント統合を設計するためのスキルとして案内されている。

## 依存関係

- READMEはClaude Codeプラグイン経由またはskills.sh経由の導入を案内している。実行時の依存関係は添付READMEに記載されていない。

## 実行条件

- Claude Codeではプラグインを追加・インストールして利用できる。他のエージェントではskills.shから導入し、エージェントを選択する。導入は既定でプロジェクト単位で、`-g`を付けるとグローバル導入になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`claude plugin marketplace add typesafe-ai/skills`の後に`claude plugin install typesafe@typesafe-ai`を実行する。他のエージェントでは`npx skills add typesafe-ai/skills --skill typesafe-ai`を実行し、利用するエージェントを選択する。

## 変更履歴

- 2027-01-01: 初回登録
