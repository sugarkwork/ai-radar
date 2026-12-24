---
name: "KiCAD MCP Server"
genre: "mcp-server"
url: "https://github.com/mixelpixx/KiCAD-MCP-Server"
repo: "mixelpixx/KiCAD-MCP-Server"
license: "MIT"
stars: 4106
language: "Python"
created: "2025-04-26"
updated: "2026-12-24"
forks: 538
open_issues: 39
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6494
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者の説明で、独立した実機検証は未確認です。READMEではKiCad 9/10対応とあります。投稿内の「無料・オープンソース」は対象リポジトリについてMITライセンスとの記載を確認しましたが、無料利用条件の詳細はREADME抜粋から確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2133853527344890266"]
fetched_at: "2026-12-24T17:25:25.140177+00:00"
---

# KiCAD MCP Server

## 出来ること

- KiCad向けのMCPサーバーとして、プロジェクト設定、回路図編集、部品配置、配線、DRC/ERC、製造用ファイルの出力に対応するとREADMEに記載されています。カスタムシンボル・フットプリントの生成、個人ライブラリ管理、JLCPCB連携、Freerouting連携、スナップショットとセッションログによる可視化も挙げられています。

## 目的・背景

- AIアシスタントからKiCadを操作してPCB設計作業を自動化するためのMCPサーバーとして説明されています。

## 依存関係

- READMEのQuick StartではKiCad 9.0以降、Node.js 18以降、Python 3.11以降を要求しています。

## 実行条件

- Windows、Linux、macOSに対応するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- KiCad 9.0以降、Node.js 18以降、Python 3.11以降を用意し、公式リポジトリをstableブランチでcloneします。続けて `npm install` と `npm run build` を実行し、Platform Guideに従ってAIクライアントを設定します。READMEによるとstableは最新リリースで、mainには未リリースの修正が含まれる場合があります。

## 変更履歴

- 2026-12-24: 初回登録
