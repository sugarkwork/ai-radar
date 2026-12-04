---
name: "Harness for Antigravity"
genre: "coding-agent"
url: "https://github.com/harness/harness-antigravity"
repo: "harness/harness-antigravity"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-10-14"
updated: "2026-10-20"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 595
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:19:01.649651+00:00"
---

# Harness for Antigravity

## 出来ること

- AntigravityからHarnessのMCPサーバーに接続し、パイプライン、デプロイ、セキュリティ、フィーチャーフラグ、プラットフォーム運用向けのワークフローを利用するためのプラグイン。READMEは71件の同梱ワークフローを案内しています。

## 目的・背景

- AntigravityとHarnessを接続するための構成とワークフローを提供します。ワークフローの詳細と前提条件はリポジトリ内のSKILLS.mdを参照するよう案内されています。

## 依存関係

- 標準のホスト型MCP構成ではHarnessアカウントでHosted MCPが有効である必要があります。代替のローカルPAT構成はNode/npx、npmおよびHarness APIへのアクセスが必要で、プロファイル選択ヘルパーにはPython 3が必要です。

## 実行条件

- 標準構成のMCPエンドポイントは https://mcp.harness.io/mcp、OAuth client IDは mcp-client です。ローカルPAT構成ではHarness API key（PATまたはSAT）とHarness環境のHTTPSベースURLを指定します。利用可能な機能や必要な権限はHarness側のモジュール、コネクター、ツール、および各ワークフローの前提条件に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AntigravityのCustomizationsからPluginsを開き、「+ Install from URL」を選んで https://github.com/harness/harness-antigravity.git を入力し、表示される手順に従います。導入後、InstalledでHarnessを確認します。接続時はSettings → CustomizationsでHarness MCP serverのAuthenticateを選び、ブラウザーの認証を完了します。

## 変更履歴

- 2026-12-04: 初回登録
