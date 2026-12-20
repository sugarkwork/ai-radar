---
name: "TDMCP"
genre: "mcp-server"
url: "https://github.com/TouchDesigner/TDMCP"
license: "unknown"
flags: ["unverified"]
risk_notes: "公開ベータのためインターフェースは変更されうる。投稿にあるFable 5.2との連携やReal-ESRGAN等の統合はREADMEでは確認できない。Shared Use Licenseは商用利用と改変を認める一方、TDMCP自体の製品としての再配布を制限する。 GitHub APIでライセンスを確認できていません。"
repo: "TouchDesigner/TDMCP"
stars: 173
forks: 8
open_issues: 9
size_kb: 6945
language: "JavaScript"
created: "2026-09-21"
updated: "2026-12-11"
archived: false
commits_30d: 7
commits_90d: 25
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/FelpsCrypto/status/2120642379007057978"]
fetched_at: "2026-12-20T21:37:06.776529+00:00"
---

# TDMCP

## 出来ること

- AIエージェントからオペレーターの作成・接続、パラメーター設定、DAT・GLSL編集、出力画像の取得、エラーやcook時間の調査ができると作者は説明する。変更はUndo履歴に入り、削除前の確認も設定できる。

## 目的・背景

- TouchDesignerのネットワーク編集と調査をMCP対応エージェントから行うためのコンポーネント。READMEによるとDerivative製で、26ツールを提供する。

## 依存関係

- TouchDesigner 2025.33230以降とstreamable-HTTP MCP対応クライアントが必要。CLI手順では導入済みのエージェントCLIを使用する。Claude Desktop用プラグインにはNode.jsが必要。

## 実行条件

- 既定ではlocalhost限定で認証が有効。ネットワーク公開にはHTTPSと認証が必要。execute_codeは利用者アカウントの権限でPythonを実行できるため、接続先と許可するクライアントを確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesからtdmcp.toxを取得し、プロジェクトへドラッグする。2. MCPページでActiveを有効にする。3. Install Forでエージェントを選び、Install ScopeはLocalにする。4. Add MCPのコマンドをプロジェクトのターミナルで実行する。5. Install Skillsを押す。Claudeプラグインで接続済みなら重複登録を避ける。6. エージェントに接続先プロジェクトを尋ねる。

## 変更履歴

- 2026-12-20: 初回登録
