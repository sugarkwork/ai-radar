---
name: "TDD Guard"
genre: "coding-agent"
url: "https://github.com/nizos/tdd-guard"
repo: "nizos/tdd-guard"
license: "MIT"
stars: 2409
language: "TypeScript"
created: "2025-07-07"
updated: "2026-12-06"
forks: 199
open_issues: 23
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 6248
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとTDD Guardは保守継続中だが、新規プロジェクトには後継のProbityを推奨している。README記載の機能・効果は作者による説明で、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2132373775928955074"]
fetched_at: "2026-12-26T21:52:08.828677+00:00"
---

# TDD Guard

## 出来ること

- Claude Codeが失敗するテストなしに実装を始めたり、現在のテスト要件を超えて実装したりするのをブロックするとREADMEは説明している。Lintルールに基づくリファクタリング支援、ルールのカスタマイズ、検証モデルの選択、セッション中の有効・無効切り替えも記載されている。これらはREADMEでの作者側の説明で、独立した動作確認は未確認。

## 目的・背景

- Claude Codeでテスト駆動開発の原則に沿うよう、テストを先に書くことやテスト要件に応じた最小限の実装を促す目的のツール。READMEは、TDD GuardがProbityへ発展したこと、新規プロジェクトにはProbityを推奨しつつ、TDD Guardも既存利用者向けに保守していることを案内している。

## 依存関係

- Node.js 22以上と、READMEに列挙された対応テストフレームワークのいずれかが必要。対応フレームワークはVitest、Jest、Storybook、pytest、PHPUnit、Go、Rust、RSpec、Minitest。

## 実行条件

- README記載の要件はNode.js 22以上および対応テストフレームワーク。Claude Codeのプロジェクトでプラグインを導入し、セットアップを行う手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトでClaude Codeを開き、`/plugin marketplace add nizos/tdd-guard`、`/plugin install tdd-guard@tdd-guard`、`/tdd-guard:setup`の順に実行する。READMEによると、セットアップでプロジェクト用のテストレポーターを設定する。

## 変更履歴

- 2026-12-26: 初回登録
