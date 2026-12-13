---
name: "Outsourcerer"
genre: "agent-framework"
url: "https://github.com/alexgreensh/outsourcerer"
repo: "alexgreensh/outsourcerer"
license: "unknown"
stars: 223
language: "Shell"
created: "2026-07-10"
updated: "2026-12-11"
forks: 19
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 39558
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121488401471852564"]
fetched_at: "2026-12-13T22:25:40.508133+00:00"
---

# Outsourcerer

## 出来ること

- 公式READMEは、Claude CodeまたはCodexのセッションから他のAIツールへ作業を委任し、並列実行や進行状況の監督、結果確認を行うツールとして説明している。作者は、複数モデルによるレビュー、エージェントの並列実行、役割定義のフォルダーを使ったfanoutも可能としている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- 作者は、複数のAIサービスを利用する際の作業の振り分けや、継続確認の手間を減らすことを目的として説明している。READMEには作者自身の利用実績として「3,253 jobs, $14.30 in cash」とあるが、独立検証された数値ではない。

## 依存関係

- READMEに記載されたClaude Codeの導入手順は、Claude Codeのプラグイン機能を使う。別の導入先としてCodex、Antigravity、Devin、Hermesへの案内も示されている。詳細な依存関係は、添付されたREADMEの範囲では確認できない。

## 実行条件

- READMEの最初の導入手順はClaude Code内でプラグインを追加・インストールする方法。作者は既存のAIサブスクリプションを使う方法と、料金が発生する操作では事前確認を求める仕組みを説明している。対応OSや各ツールの詳細なバージョン要件は、添付されたREADMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のClaude Codeでの手順：1. `/plugin marketplace add alexgreensh/outsourcerer` 2. `/plugin install outsourcerer@outsourcerer` 3. `Use Outsourcerer. What can you run for me?` と依頼する。これはREADMEに記載された手順で、実用・再現性は独立確認していない。

## 変更履歴

- 2026-12-13: 初回登録
