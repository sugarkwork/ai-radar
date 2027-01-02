---
name: "Happier"
genre: "coding-agent"
url: "https://github.com/happier-dev/happier"
repo: "happier-dev/happier"
stars: 2971
forks: 341
open_issues: 188
size_kb: 3491575
language: "TypeScript"
created: "2025-12-16"
updated: "2027-01-02"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/shenxiankk/status/2129987803811340720"]
fetched_at: "2027-01-02T11:06:56.414578+00:00"
---

# Happier

## 出来ること

- READMEでは、Claude Code、Codex、OpenCode、Piなどのコーディングエージェントを自分のマシン上で並行利用し、スマートフォン、デスクトップ、ブラウザーからセッションの確認・操作・承認を行えると説明している。セッション中に別のエージェントへ切り替える機能や、エージェント間でサブエージェントを使う例も記載されている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、利用者がデスクにいなくても複数のコーディングエージェントの作業を確認・操作できる、複数端末向けのコントロール環境として紹介している。既存のエージェントのサブスクリプションを使う構成と説明されている。

## 依存関係

- READMEに明記された利用上の前提は、利用するコーディングエージェントとその既存サブスクリプション。詳細な依存パッケージは添付READMEの範囲では確認できない。

## 実行条件

- READMEにはmacOS・Linux向けとWindows向けのCLIインストール手順、macOS・Windows・Linux向けデスクトップアプリの案内、iOS・Android向けアプリの案内がある。サインイン後、アプリでマシン・フォルダー・エージェントを選んでセッションを開始するか、プロジェクトフォルダーで `happier`、`happier codex`、`happier opencode` を実行する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨手順は、デスクトップアプリをインストールしてCLIとデーモンを設定し、アプリにサインインして **New session** からマシン、フォルダー、エージェントを選ぶ方法。ターミナルで始める場合は、READMEのOS別インストール手順を実行した後、プロジェクトフォルダーで `happier`（Claude Code）、`happier codex`、または `happier opencode` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
