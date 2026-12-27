---
name: "aseprite-mcp"
genre: "mcp-server"
url: "https://github.com/Vollkorn-Games/aseprite-mcp"
repo: "Vollkorn-Games/aseprite-mcp"
license: "MIT"
stars: 4
language: "TypeScript"
created: "2026-03-01"
updated: "2026-09-02"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 143
archived: false
flags: ["unverified"]
risk_notes: "Museとの接続・互換性はREADMEで確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137162328554516952"]
fetched_at: "2026-12-27T20:03:57.147090+00:00"
---

# aseprite-mcp

## 出来ること

- AsepriteをMCP経由で操作するサーバー。READMEにはスプライトの作成・編集、ピクセル描画、レイヤーやフレーム、パレットの管理、アニメーション操作、PNG・スプライトシート・GIFの書き出しなどが記載されている。68個のツール、14カテゴリとREADMEは説明している。

## 目的・背景

- AIアシスタントがAsepriteでピクセルアートを作成・編集し、画像を見て反復調整する用途を掲げる。これはREADMEに記載された設計目的で、実用上の効果を独立に確認したものではない。

## 依存関係

- Node.js 18以上、Luaスクリプト対応のAseprite 1.2.10以上、pnpmが必要とREADMEに記載。サーバーはAsepriteのバッチモードとLuaスクリプトを使う。

## 実行条件

- READMEの手順はリポジトリをcloneし、`pnpm install`、`pnpm build`を実行後、MCPクライアントにNode.jsでビルド済みサーバーを起動する設定を追加するもの。Asepriteは一般的なインストール先から自動検出され、検出できない場合は`ASEPRITE_PATH`を設定する。READMEにはClaude Code、Claude Desktop、Cline、Cursorの設定例がある。Museの設定例や対応確認はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/Vollkorn-Games/aseprite-mcp.git`、`cd aseprite-mcp`、`pnpm install`、`pnpm build`を実行する。続けてREADME記載のMCPクライアント設定に`node /path/to/aseprite-mcp/build/index.js`を登録する。

## 変更履歴

- 2026-12-27: 初回登録
