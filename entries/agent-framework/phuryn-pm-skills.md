---
name: "PM Skills Marketplace"
genre: "agent-framework"
url: "https://github.com/phuryn/pm-skills"
repo: "phuryn/pm-skills"
license: "MIT"
stars: 28906
language: "unknown"
created: "2026-03-01"
updated: "2026-11-08"
forks: 2895
open_issues: 54
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 23119
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は100以上のPMスキルとしていますが、確認した公式READMEは72スキルと記載しています。 元投稿は100以上のスキルと説明していますが、確認したREADMEは72スキル・42ワークフローと記載しています。READMEの記載を本文に採用しました。導入手順の実用性や再現性は独立確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135337207892169110"]
fetched_at: "2026-12-22T17:29:25.315239+00:00"
---

# PM Skills Marketplace

## 出来ること

- 公式READMEは、製品発見、戦略、実行、ローンチ、成長などを扱うPM向けスキルとワークフローを提供すると説明しています。確認したREADMEの概要では72スキル、42ワークフロー、9プラグインです。作者は、各スキルがPMフレームワークやガイド付きワークフローを提供すると説明しています。

## 目的・背景

- 公式READMEは、一般的なAIの文章生成に構造を加え、製品判断に使うフレームワークや段階的なワークフローを提供する目的を掲げています。これはREADME上の作者による説明で、判断の質への効果を独立に測定した結果ではありません。

## 依存関係

- READMEのClaude Code向け手順はClaude CLIを使います。Codex CLI向け手順はCodex CLIを使います。他の対応アシスタントでは、スキル形式を読み込めるツールが必要です。

## 実行条件

- Claude Codeでは、README記載の `claude plugin marketplace add phuryn/pm-skills` でマーケットプレイスを追加し、続けて必要なプラグインを `claude plugin install <plugin>@pm-skills` で導入します。Codex CLIでは `codex plugin marketplace add phuryn/pm-skills` の後、必要なプラグインを `codex plugin add <plugin>@pm-skills` で導入します。READMEによれば、Codexではプラグイン内のスラッシュコマンドはCodexコマンドとして実行されず、ワークフローを自然文で依頼します。Gemini CLI、OpenCode、Cursor、Kiroについてはスキルフォルダーを各ツールの指定先へコピーする方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIの場合、公式READMEの例に従い `codex plugin marketplace add phuryn/pm-skills` を実行してから、使うプラグインを `codex plugin add pm-product-discovery@pm-skills` のように追加します。導入後は、READMEの説明に沿って `/discover` などのワークフローを自然文で依頼します。コマンドは実行していません。

## 変更履歴

- 2026-12-22: 初回登録
