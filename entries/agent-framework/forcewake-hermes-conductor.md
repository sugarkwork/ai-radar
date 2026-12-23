---
name: "Hermes Conductor"
genre: "agent-framework"
url: "https://github.com/forcewake/hermes-conductor"
repo: "forcewake/hermes-conductor"
license: "MIT"
stars: 87
language: "unknown"
created: "2026-08-23"
updated: "2026-08-25"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3578
archived: false
flags: ["unverified"]
risk_notes: "READMEが提示された範囲ではQuickstartの途中で途切れており、最後までの実行手順は確認できません。READMEにある本番運用の実績・効果は作者の説明で、独立した実測としては確認していません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135586249020694801"]
fetched_at: "2026-12-23T05:46:16.242547+00:00"
---

# Hermes Conductor

## 出来ること

- Hermes Agentをkanbanコントローラーとして、Claude Code、OpenCode、Codex CLI、MiMoなどの外部コーディングCLIを作業レーンで動かす構成例と運用プレイブックを提供します。READMEでは、各レーンを別々のgit worktreeで実行し、エージェントの自己申告を完了根拠にせず、コントローラーが差分やテストを確認する方針を説明しています。これらはREADMEに記された設計・主張です。

## 目的・背景

- READMEは、同じcheckoutへの並行変更、古いHEADを使うレーン、根拠なしの完了扱いなどの運用上の失敗を避けるためのパターン集として説明しています。作者は資料が18のproduction board、367 cards、566 agent dispatchesをもとにまとめられたと述べていますが、これらの実績は独立に検証されていません。

## 依存関係

- Quickstartの前提として、Hermes Agent v0.20以降とkanban dispatcherの有効化（kanban.dispatch_in_gateway: true）が記載されています。外部コーディングCLIを使う構成ですが、各CLIの導入方法や必要バージョンは提示されたREADME範囲では確認できません。

## 実行条件

- READMEでは、Hermes Agentが稼働しkanban dispatcherが有効であることを前提としています。外部CLIの対応環境や追加のOS・依存条件は、提示されたREADME範囲からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は、コントローラー用プロファイルで `hermes skills install forcewake/hermes-conductor/skills/kanban-orchestrator`、各ワーカープロファイルで `hermes skills install forcewake/hermes-conductor/skills/kanban-worker` を実行するものです。Quickstartは `hermes kanban init` の後に `hermes kanban create` を実行する例の途中まで確認できますが、コマンド例の続きは提示されていません。

## 変更履歴

- 2026-12-23: 初回登録
