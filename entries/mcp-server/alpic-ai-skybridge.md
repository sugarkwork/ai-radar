---
name: "Skybridge"
genre: "mcp-server"
url: "https://github.com/alpic-ai/skybridge"
repo: "alpic-ai/skybridge"
license: "MIT"
stars: 2229
language: "TypeScript"
created: "2025-10-07"
updated: "2026-12-24"
forks: 148
open_issues: 44
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 55
size_kb: 50329
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2123800413396938849"]
fetched_at: "2026-12-26T02:41:19.234608+00:00"
---

# Skybridge

## 出来ること

- MCP AppsとMCPサーバーを構築するフルスタックReactフレームワークです。READMEでは、Claude、ChatGPT、VSCodeなどMCP Apps対応クライアント向けのアプリ、ローカルエミュレーター付き開発サーバー、ホットモジュールリロード、MCPサーバーからReactビューまでの型推論、React Query風のhooks、エージェント向けskill・CLI・開発ツールAPIを機能として挙げています。これらはREADMEに記載された機能説明で、独立した動作検証はしていません。

## 目的・背景

- READMEによると、MCP AppsはMCPサーバーからリッチな対話型UIを提供する拡張であり、利用者・UI・モデル間の連携に対応したUXや開発ツールが必要です。Skybridgeは、低レベルなSDKにhooks、型安全性、HMRなどを加える目的で作られています。

## 依存関係

- READMEはTypeScriptとReactを基盤として説明しています。Node.js互換の環境でセルフホストできると記載されています。追加の依存パッケージや必要バージョンは、提示されたREADME部分からは確認できません。

## 実行条件

- READMEには、利用者向けの初期化コマンドとして `npm create skybridge@latest my-app`、エージェント向けskillの追加コマンドとして `npx skills add alpic-ai/skybridge -s skybridge` が記載されています。Node.js互換のホスティング環境でセルフホスト可能との説明があります。Node.jsやnpmの最低バージョン、各クライアントの対応バージョンは提示されたREADME部分から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトを作る場合は `npm create skybridge@latest my-app` を実行します。コーディングエージェント向けskillを導入する場合は `npx skills add alpic-ai/skybridge -s skybridge` を実行し、READMEにある例のように新規MCPアプリ作成、既存MCPサーバーの移行、ビュー追加を依頼できます。

## 変更履歴

- 2026-12-26: 初回登録
