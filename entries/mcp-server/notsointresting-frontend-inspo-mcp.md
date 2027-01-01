---
name: "frontend-inspo-mcp"
genre: "mcp-server"
url: "https://github.com/notsointresting/frontend-inspo-mcp"
repo: "notsointresting/frontend-inspo-mcp"
license: "MIT"
stars: 17
language: "JavaScript"
created: "2026-09-02"
updated: "2026-12-24"
forks: 2
open_issues: 35
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 73
size_kb: 948
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは途中までのため、後半に記載されている可能性のある個別ソースの一覧・条件は確認できていない。READMEの「thousands of copy-paste UI components」などの紹介文は作者の説明であり、独立した実用性の確認ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138882772701708609"]
fetched_at: "2027-01-01T18:34:16.808205+00:00"
---

# frontend-inspo-mcp

## 出来ること

- READMEによると、MCP互換エージェントから89の公開ソースを検索し、React/TSX、Tailwind、HTML/CSS/JS、GLSL、デザイントークンなどのコードを取得する。3D/WebGLのソースやHDRI・PBRテクスチャ等の無料デザイン素材も対象として挙げている。

## 目的・背景

- 人がブラウザーで閲覧するコンポーネント集などを、AIコーディングエージェントが検索・比較し、コードを参照できるようにするローカルMCPサーバーとして紹介されている。

## 依存関係

- READMEの導入例はMCPクライアント設定からnpxでパッケージを取得・実行する方式。Node 22以上と記載されている。個別ソースの依存条件は添付READMEの確認範囲では不明。

## 実行条件

- READMEはNode 22以上を掲げ、Claude Desktop、Claude Code、Cursorの設定例を掲載している。MCP互換エージェントでの利用を想定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアント設定に `frontend-inspo` サーバーとして `command: npx`、`args: ["-y", "frontend-inspo-mcp"]` を追加し、クライアントを再起動する。READMEにはClaude Desktop、Claude Code、Cursor向けの設定先も記載されている。

## 変更履歴

- 2027-01-01: 初回登録
