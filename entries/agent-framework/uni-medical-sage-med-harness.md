---
name: "Sage Med-Harness"
genre: "agent-framework"
url: "https://github.com/uni-medical/Sage-Med-Harness"
repo: "uni-medical/Sage-Med-Harness"
license: "CC0-1.0"
stars: 104
language: "JavaScript"
created: "2026-12-02"
updated: "2026-12-25"
forks: 17
open_issues: 0
commits_30d: 72
commit_cadence: "daily"
commits_90d: 88
size_kb: 220335
archived: false
flags: ["unverified"]
risk_notes: "元投稿が述べるApple Health MCPサーバーの修正内容は、提供されたREADMEでは確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/chdb_io/status/2139146112758108644"]
fetched_at: "2027-01-02T01:12:33.107676+00:00"
---

# Sage Med-Harness

## 出来ること

- READMEによると、医療タスク向けにSkills、MCPサーバー、CLIツール、DSHプラグインを検索・調査し、依存関係や代替候補を確認して導入できます。DSH Agent Workbenchまたは`sagemed-cli`の`metaharness`で、コンポーネントの組み立てとタスク実行を行う構成です。

## 目的・背景

- READMEは、医療AIエージェントが利用する機能を見つけ、調査し、組み合わせて再利用できるコンポーネントエコシステムとして説明しています。タスク実行のフィードバックを使ってエージェントを改善する機能も掲げていますが、効果の独立検証は提供資料にありません。

## 依存関係

- CLIの要件はNode.js 24.9以降です。WorkbenchはDSH Harnessの指定版に対応するとREADMEに記載されています。

## 実行条件

- CLIはnpmでグローバルインストールして使用します。`metaharness`の実行前にはREADMEが案内するランタイムとモデルの初期設定が必要です。WorkbenchはDSH Desktop、WebまたはCLIから導入する手順が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの場合、`npm install -g sagemed-cli`で導入し、`sagemed-cli search "PubMed literature search" --limit 5`で検索、`sagemed-cli inspect "<entry-id>"`で調査します。導入前に` sagemed-cli install "<entry-id>" --dry-run`で計画を確認できます。Workbenchの例では、DSH CLIから`dsh plugin --profile web add sagemed-harness@0.1.5`を実行します。

## 変更履歴

- 2027-01-02: 初回登録
