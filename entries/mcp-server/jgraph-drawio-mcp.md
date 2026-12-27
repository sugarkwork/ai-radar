---
name: "draw.io MCP Server"
genre: "mcp-server"
url: "https://github.com/jgraph/drawio-mcp"
repo: "jgraph/drawio-mcp"
license: "AGPL-3.0"
stars: 6038
language: "JavaScript"
created: "2026-02-02"
updated: "2026-12-26"
forks: 379
open_issues: 4
commits_30d: 99
commit_cadence: "daily"
commits_90d: 100
size_kb: 18478
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2136967041664102807"]
fetched_at: "2026-12-27T00:52:14.137628+00:00"
---

# draw.io MCP Server

## 出来ること

- draw.io MCP Serverは、AIアシスタントからdraw.io図を作成・表示するための公式MCPサーバーです。READMEは、チャット内に図を表示するMCP App Server、ブラウザーでエディターを開くMCP Tool Server、`.drawio`や画像・PDFを生成するAssistant Plugins、draw.io URLを生成するProject Instructionsの4方式を案内しています。対応形式や出力は方式ごとに異なります。MCP App Serverの`create_diagram`はdraw.io XML、Mermaid、PlantUML、draw.io CSVを扱い、`search_shapes`はdraw.ioライブラリの図形を検索します。

## 目的・背景

- READMEによると、このリポジトリはAIアシスタントからdraw.ioエディターで図を作成・開くための連携手段を提供します。Mermaidからdraw.ioで編集可能な図形への変換も説明されています。READMEは変換テストの存在を挙げる一方、一部の図種では要素が描画として残る制限も記載しています。

## 依存関係

- ローカルで動かすMCP App ServerはNode.jsまたはDockerイメージで実行でき、Cloudflare Workersへのデプロイ方法もREADMEに記載されています。MCP Tool Serverはnpmパッケージとして案内されています。Assistant PluginsのMermaid変換にはdraw.io Desktop、またはChrome・Edge・Chromiumのいずれかが必要と説明されています。

## 実行条件

- ホスト型MCP App Serverのエンドポイントは`https://mcp.draw.io/mcp`です。利用にはMCP Apps対応ホストが必要とREADMEは説明しています。Assistant PluginsでPNG・SVG・PDFを書き出す場合はdraw.io Desktopが必要です。ローカル運用のセキュリティ設定として、READMEはループバック待受け、DNS rebinding対策、任意のBearer token認証を説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCP App Serverを使う場合、対応するAIアシスタントにリモートMCPサーバーとして`https://mcp.draw.io/mcp`を追加します。ローカルのMCP Tool ServerやAssistant Pluginsなど、別方式の設定手順はREADMEがリンクするdraw.io公式セットアップ資料を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
