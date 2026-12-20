---
name: "rive-mcp"
genre: "mcp-server"
url: "https://github.com/ODU33104/rive-mcp"
flags: ["unverified"]
risk_notes: "README冒頭では改変・フォーク・再配布に著者の事前書面許可が必要とされる。LICENSE本文は未確認。機能と品質は著者の説明に基づく。 GitHub APIでライセンスを確認できていません。"
repo: "ODU33104/rive-mcp"
stars: 40
forks: 7
open_issues: 41
size_kb: 48028
language: "TypeScript"
created: "2026-07-17"
updated: "2026-12-11"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/FelpsCrypto/status/2120642379007057978"]
fetched_at: "2026-12-20T21:37:59.527032+00:00"
---

# rive-mcp

## 出来ること

- ClaudeなどのMCPクライアントから.rivファイルを生成・編集・検査・描画できる。ローカルStudioではテンプレートの色や速度の変更、状態機械の操作、プレビュー、書き出しを提供する。

## 目的・背景

- Riveエディターを起動せずに、Riveアニメーションの制作と確認をローカルで進めるためのサーバー。

## 依存関係

- Node.js 20以降、Chromium、@rive-app/canvas-advancedのWASMランタイムを使用する。

## 実行条件

- StudioはMCPクライアント不要。描画にはヘッドレスChromiumを使用する。Canvas2DにはREADMEが示す制限がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx playwright-core install chromium` でChromiumを準備し、`npx -y rive-mcp-server doctor --json` で診断する。`npx -y rive-mcp-server studio` を実行し、表示された非公開Studio URLを開いてTemplatesを選択する。

## 変更履歴

- 2026-12-20: 初回登録
