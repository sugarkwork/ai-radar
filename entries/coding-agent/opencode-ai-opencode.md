---
name: "OpenCode"
genre: "coding-agent"
url: "https://github.com/opencode-ai/opencode"
repo: "opencode-ai/opencode"
license: "MIT"
stars: 13975
language: "Go"
created: "2025-03-16"
updated: "2025-09-18"
forks: 1813
open_issues: 157
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1374
archived: true
flags: ["unverified"]
risk_notes: "このリポジトリはアーカイブ済みで、READMEは開発継続先をCharmチームのCrushとして案内している。投稿にあるDeepSeek V4.1 Flash Free、Antigravity CLI、TinyFishの無料枠や、無料スタック全体の実用性はこのREADMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/JakerJoe1/status/2131278342091596253"]
fetched_at: "2026-12-27T20:27:25.491320+00:00"
---

# OpenCode

## 出来ること

- ターミナル上でAIモデルと対話し、コーディング作業やデバッグを支援するGo製CLI/TUI。READMEには複数のAIプロバイダー、セッション管理、コマンド実行・ファイル検索・コード変更、LSP連携、MCPサーバー設定が記載されている。

## 目的・背景

- 開発者向けのAI支援をターミナルから利用するプロジェクト。READMEは本リポジトリがアーカイブ済みで、開発継続先としてCrushを案内している。

## 依存関係

- READMEはSQLiteによる会話・セッション保存、LSP連携、複数の外部AIプロバイダーを記載。詳細な依存パッケージ一覧や必須バージョンは、提示されたREADME本文から確認できない。

## 実行条件

- README記載の導入方法はインストールスクリプト、Homebrew（macOS/Linux）、AUR（Arch Linux）、Go install。利用するプロバイダーに応じてAPIキー等の設定が必要となる場合がある。OS別の対応範囲や各プロバイダーの料金・無料枠は、このREADMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従って対応する方法で導入し、必要なプロバイダー設定を行ってから `opencode` を実行する。特定の作業ディレクトリで起動する場合は `opencode -c /path/to/project` を使う。

## 変更履歴

- 2026-12-27: 初回登録
