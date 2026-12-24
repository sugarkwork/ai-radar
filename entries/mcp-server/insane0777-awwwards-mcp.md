---
name: "awwwards-mcp"
genre: "mcp-server"
url: "https://github.com/INSANE0777/Awwwards-mcp"
repo: "INSANE0777/Awwwards-mcp"
license: "MIT"
language: "TypeScript"
archived: false
stars: 1400
forks: 91
open_issues: 9
size_kb: 179096
created: "2026-09-18"
updated: "2026-12-23"
commits_30d: 98
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/dextune/status/2123031041799832042"]
fetched_at: "2026-12-24T02:25:42.779953+00:00"
---

# awwwards-mcp

## 出来ること

- READMEによると、MCPサーバーを通じてAIコーディングエージェントが自然言語でAwwwardsのサイトを検索し、スクリーンショット、色、タイポグラフィ、技術スタック、ページ構造などを参照できます。任意URLのページ分析、スクロール・ホバー時の動きの調査、ページのセクション単位での再構築、Vite・Astro・Next.js形式への変換、構造と動きの検証機能も記載されています。これらはREADMEが説明する機能で、個別環境での動作を独立検証した結果ではありません。

## 目的・背景

- AIコーディングエージェントに実在サイトのデザイン参考情報と再構築用の証拠を提供することを目的とする、とREADMEに記載されています。

## 依存関係

- 基本利用はnpx経由で可能とREADMEにあります。ブラウザーを使うキャプチャ・分析機能には、グローバルインストールしたPlaywrightとffmpeg-static、およびPlaywright用Chromiumが必要とされています。

## 実行条件

- Node.js 22.13以上が必要です。Claude CodeまたはCodexでは、READMEに示された `claude mcp add awwwards -- npx -y awwwards-mcp` または `codex mcp add awwwards -- npx -y awwwards-mcp` で追加できます。ほかのMCPクライアントではREADME記載の `mcpServers` JSON形式を使えます。ブラウザー機能を使う場合は、README記載のグローバルインストールとChromium導入が別途必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.13以上を用意します。2. Claude Codeでは `claude mcp add awwwards -- npx -y awwwards-mcp`、Codexでは `codex mcp add awwwards -- npx -y awwwards-mcp` を実行します。3. ブラウザー機能を使う場合は `npm install -g awwwards-mcp playwright ffmpeg-static` と `npm exec --global -- playwright install chromium` を実行し、クライアント設定をインストール済みコマンドに向けます。

## 変更履歴

- 2026-12-24: 初回登録
