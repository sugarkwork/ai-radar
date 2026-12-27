---
name: "Godot MCP"
genre: "mcp-server"
url: "https://github.com/SrDarkoll/godot-mcp"
repo: "SrDarkoll/godot-mcp"
license: "MIT"
stars: 8
language: "TypeScript"
created: "2026-09-07"
updated: "2026-11-08"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 38
size_kb: 11595
archived: false
flags: ["unverified"]
risk_notes: "READMEの「Gemini 3.8 Flashが100%自律でゲームを作成した」という記述は作者による報告で、独立した実測結果としては確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maxdkhye/status/2131354614549406107"]
fetched_at: "2026-12-27T17:40:28.774538+00:00"
---

# Godot MCP

## 出来ること

- Godot 4.xに接続するMCPサーバー。READMEでは、シーンツリーの調査、2D/3Dノードやリソースの作成・編集、アニメーション編集、ライブDAPデバッグ、2D/3Dビューポートや実行中画面のキャプチャなどを説明している。ツールは8つのプロファイルに分かれ、合計194個と記載。

## 目的・背景

- AIコーディングアシスタントがGodotエディターや実行中のゲームを操作・調査できるようにし、コードだけでは得にくいシーン構造や画面の情報を扱うためのMCPサーバー。

## 依存関係

- README記載の構成は、MCPクライアント、Node.js 22以上のGodot MCPサーバー、Godot Engineとプロジェクト内のGodotアドオン。サーバーとエンジン間は認証付きのloopback WebSocketで接続する。

## 実行条件

- READMEが検証済みとして示す対象はWindows上のGodot 4.6.3。Godot 4.xの他のマイナーバージョンは、個別の統合確認が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 各Godotプロジェクトフォルダーで、README記載の順に `npm install -g @srdarkx/godot-mcp@latest`、`godot-mcp upgrade --dry-run`、`godot-mcp upgrade`、`godot-mcp doctor` を実行する。npmパッケージの更新だけではプロジェクトのアドオンや固定されたクライアント起動設定は更新されない。

## 変更履歴

- 2026-12-27: 初回登録
