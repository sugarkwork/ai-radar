---
name: "mcp-monetize"
genre: "mcp-server"
url: "https://github.com/RitualDev-Lab/mcp-monetize"
repo: "RitualDev-Lab/mcp-monetize"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は独立検証していない。3行という説明はラッパー部分を指し、決済リンクや決済側の設定が必要。ベンチマーク値は作者の提示値。"
stars: 3
forks: 3
open_issues: 7
size_kb: 389
language: "TypeScript"
created: "2026-11-04"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 45
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:47:06.679503+00:00"
---

# mcp-monetize

## 出来ること

- MCPツールの呼び出しに無料枠と課金リンクを設定する。READMEではDodo Payments、Stripe、カスタム決済の設定と、メモリ・SQLite・Redis・JSONによる残高保存を紹介している。

## 目的・背景

- MCPサーバー運営者がツールの利用回数を管理し、無料枠終了時に決済リンクを返すためのSDK。作者はオフラインのトークン検証を0.2ms未満と説明している。実測値は本調査では確認していない。

## 依存関係

- TypeScriptの例では @modelcontextprotocol/sdk、zod、@ritualdev-lab/mcp-monetize を使用する。課金には checkoutUrl の指定が必要。Redis例では接続URLとトークンを環境変数に設定する。

## 実行条件

- READMEはNode.js 20以上、Python 3.10以上、Linux・macOS・Windowsを記載。SQLiteアダプターは node:sqlite を使用するため、そのモジュールが利用できるNode.js環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は npm install @ritualdev-lab/mcp-monetize で導入し、ツールハンドラーを withMcpMonetization() で包む。checkoutUrl、priceLabel、freeTierCalls を設定する。デモ用コマンドは npx -y @ritualdev-lab/mcp-monetize demo。

## 変更履歴

- 2026-12-22: 初回登録
