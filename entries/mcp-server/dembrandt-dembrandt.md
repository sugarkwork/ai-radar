---
name: "Dembrandt"
genre: "mcp-server"
url: "https://github.com/dembrandt/dembrandt"
repo: "dembrandt/dembrandt"
stars: 4350
forks: 373
open_issues: 4
size_kb: 8621
language: "TypeScript"
created: "2025-11-22"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 60
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2134024150255649175"]
fetched_at: "2026-12-23T10:20:53.897094+00:00"
---

# Dembrandt

## 出来ること

- READMEによると、Webページの色、フォント、余白、境界線、影、動き、コンポーネントの状態などを抽出する。DTCG、Tailwind v4、shadcn/ui、DESIGN.md形式への出力やMCP経由の取得に対応する。shadcn/ui出力は観測されたスロットのみ。

## 目的・背景

- 既存サイトの設計要素を調査し、デザイントークンとして再利用するためのCLI・MCPサーバー。READMEではPlaywrightでページを描画し、DOMの計算済みスタイルを分析すると説明している。抽出結果の完全性や生成ページの美観改善は独立検証していない。

## 依存関係

- READMEではNode.js 20以上が必要。初回CLI実行時に対応するChromiumをPlaywright共有キャッシュへ取得する。MCP利用前はブラウザーの事前準備が必要。

## 実行条件

- CLIはnpmまたはnpxで利用する。MCP連携には対応クライアントとブラウザーの準備が必要。READMEのライセンス表記はMIT。認証付きページ向けの設定もあるが、利用権限のあるサイトで使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では `npx dembrandt dembrandt.com` で抽出する。shadcn/ui形式は `npx dembrandt dembrandt.com --shadcn`。MCPを使う場合は `npx dembrandt install-browser` で準備し、Claude Codeでは `claude mcp add --transport stdio dembrandt -- npx -y dembrandt mcp` で追加する。

## 変更履歴

- 2026-12-23: 初回登録
