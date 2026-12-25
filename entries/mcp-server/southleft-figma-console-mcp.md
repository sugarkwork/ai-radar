---
name: "Figma Console MCP Server"
genre: "mcp-server"
url: "https://github.com/southleft/figma-console-mcp"
flags: ["unverified"]
risk_notes: "READMEはv2.5.2を最新と記載。機能数やトークン削減量は作者の説明で、独立実測ではない。Remote SSEは読み取り専用で、編集にはNPX・Local GitまたはCloud Modeが必要。"
repo: "southleft/figma-console-mcp"
stars: 3668
forks: 327
open_issues: 27
size_kb: 7154
language: "TypeScript"
created: "2025-10-05"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136203762239000607"]
fetched_at: "2026-12-25T05:28:04.854581+00:00"
---

# Figma Console MCP Server

## 出来ること

- READMEによると、Figmaの変数・コンポーネント・スタイルの取得、デザイントークンの書き出しと同期、デザインとコードの比較、アクセシビリティ検査、コンポーネントやフレームの作成が可能。書き込みやリアルタイム監視の可否は接続方式による。

## 目的・背景

- AIエージェントにFigmaのトークン、バリアント、バインディング、状態を構造化して渡し、既存のデザインシステムに沿った実装や差分確認を支援するMCPサーバー。

## 依存関係

- 推奨のNPX方式ではNode.js 18以上、Figma Desktop、MCPクライアントが必要。READMEではCloud ModeとRemote SSEにNode.jsは不要としている。

## 実行条件

- NPX・Local GitはREADME上で158ツール、Cloud Modeはペアリング後127ツール。Remote SSEは読み取り専用の一部ツールを提供する。NPX・Local GitとCloud ModeではDesktop Bridgeプラグインを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのNPX手順では、Node.js 18以上とFigma Desktop、MCPクライアントを用意し、Figmaの個人アクセストークンを作成する。必要な読み取り権限とCommentsの読み書き権限を設定する。Variables権限はEnterprise向けの任意項目。更新後はDesktop Bridgeプラグインを再インポートするよう案内されている。

## 変更履歴

- 2026-12-25: 初回登録
