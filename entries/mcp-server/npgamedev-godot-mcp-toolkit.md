---
name: "Godot MCP Toolkit"
genre: "mcp-server"
url: "https://github.com/NPGameDev/godot-mcp-toolkit"
repo: "NPGameDev/godot-mcp-toolkit"
license: "unknown"
stars: 161
forks: 15
open_issues: 12
size_kb: 6856
language: "GDScript"
created: "2026-04-14"
updated: "2026-11-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2127130484258095375"]
fetched_at: "2026-11-30T05:35:09.975141+00:00"
---

# Godot MCP Toolkit

## 出来ること

- Godotエディタ内でMCPサーバーを動かし、AIコーディングアシスタントからシーン作成、スクリプト編集、ノード確認、プレイテスト実行と結果の読み取りなどを行える。READMEは150以上の操作を説明し、Godotのバージョンによって利用可能な操作が異なるとしている。

## 目的・背景

- AIアシスタントからGodot開発環境を操作できるようにするコミュニティ製ツール。READMEによると、拡張APIからGDScriptで独自ツールを登録できる。

## 依存関係

- MCPクライアントと、接続用のnpmパッケージ「@npgamedev/godot-mcp-server」を使用する。READMEではNode.js 22以降が必要とされている。

## 実行条件

- Godot 4.2以降、Windows・macOS・Linuxのデスクトップ環境が対象。Godotエディタでプラグインを有効化し、MCPクライアントの設定を行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Godot Asset StoreまたはGitHub Releasesからプラグインを導入し、Project Settings → Pluginsで「Godot MCP Toolkit」を有効化する。続いてProject → Tools → MCP Toolkit → Write .mcp.jsonを実行し、MCPクライアントから接続する。

## 変更履歴

- 2026-12-04: 初回登録
