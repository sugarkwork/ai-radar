---
name: "Codex Automation Recommender"
genre: "coding-agent"
url: "https://github.com/Fabbio-Boli/codex-automation-recommender"
repo: "Fabbio-Boli/codex-automation-recommender"
license: "Apache-2.0"
stars: 11
language: "unknown"
created: "2026-11-03"
updated: "2026-11-03"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 21
archived: false
flags: ["unverified"]
risk_notes: "プラグインの対応状況やCLIの導入手順はCodexの利用面・バージョンによって変わる場合があります。READMEも手順が変更され得るとしています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130957959878398225"]
fetched_at: "2026-12-28T02:52:29.638535+00:00"
---

# Codex Automation Recommender

## 出来ること

- 対象リポジトリのマニフェスト、ソースのimport、文書、CI設定などを読み、技術構成や作業の流れを整理します。既存のCodex設定、繰り返し作業、手動チェック、外部情報の不足、安全上の制約を確認し、AGENTS.md、再利用可能なskills、custom agents、hooks、MCP servers、plugins、組み込み機能から根拠のある候補を提案します。推奨候補にはリポジトリ内の根拠、利点、トレードオフ、要件、次の手順を添える設計です。READMEは、プラグイン自身がツール導入、ファイル編集、設定変更、サービス接続を行わない助言用と説明しています。

## 目的・背景

- プロジェクトの実情を調べてから、どのCodex機能を追加・利用する価値があるか判断するための第三者製プラグインです。作者はFabbio Boli。READMEによると、元のワークフローをCodex向けに書き直して再構成した独立コミュニティプロジェクトで、OpenAIの公式製品・推奨品ではありません。

## 依存関係

- READMEでは、プラグイン自体に追加パッケージ、APIキー、MCPサーバー、外部アカウント、ヘルパースクリプトは不要とされています。外部の機能対応や導入手順を確認する場合はインターネット接続が役立つものの、必須ではないとの説明です。

## 実行条件

- プラグインマーケットプレイスとskillsに対応するCodexのバージョン・利用面が必要です。調査対象のリポジトリをCodexで開き、そのファイルを読み取れる必要があります。READMEは、利用面やバージョンによってプラグイン対応が異なると記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codex CLIで `codex plugin marketplace add Fabbio-Boli/codex-automation-recommender --sparse .agents/plugins --sparse plugins/codex-automation-recommender` を実行します。
2. Codexを再起動し、Plugins Directoryから `codex-automation-recommender-marketplace` を選んで `Codex Automation Recommender` をインストールします。
3. 新しいCodexセッションでレビュー対象のリポジトリを開き、`$codex-automation-recommender` を呼び出して分析を依頼します。

READMEには、CLIコマンドが利用できない場合は現在のCodexアプリのプラグイン／マーケットプレイス画面を使うか、公式ガイドを参照するよう記載されています。

## 変更履歴

- 2026-12-28: 初回登録
