---
name: "Godot MCP - Full Control"
genre: "mcp-server"
url: "https://github.com/tugcantopaloglu/godot-mcp"
repo: "tugcantopaloglu/godot-mcp"
license: "MIT"
stars: 545
language: "TypeScript"
created: "2026-02-08"
updated: "2026-11-28"
forks: 78
open_issues: 12
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 239
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2126873532684759501"]
fetched_at: "2026-11-30T01:35:03.011103+00:00"
---

# Godot MCP - Full Control

## 出来ること

- READMEによると、Godotを操作するためのMCPサーバーで、159個のツールを提供すると説明されています。シーンやプロジェクト設定の読み書き、ノード・プロパティ・シグナルの操作、実行中ゲームの状態確認、スクリプト検証、入力・カメラ・物理・音声・アニメーションの制御、プロジェクト作成やエクスポートなどが列挙されています。`game_eval`は実行中ゲーム内で任意のGDScriptを実行する機能として記載されています。これらはREADMEに記された機能であり、独立した動作確認はしていません。

## 目的・背景

- READMEは、元のgodot-mcpを基盤として拡張し、基本的なプロジェクト管理とシーン作成を中心とする20ツールから159ツールへ拡張したと説明しています。

## 依存関係

- READMEは、MCPサーバー、Godot、ヘッドレスGDScript操作システム、および実行時のTCP通信サーバーについて説明しています。個別の導入依存パッケージは、確認できたREADME範囲からは特定できません。

## 実行条件

- READMEによると、3.0の修正・機能にはGodot 4.4以降が必要で、最新のGodot 4.7で動作したと作者が報告しています。生成されるエクスポート手順とDockerfileは既定でGodot 4.7.2 stableを対象とし、別バージョンは`godotVersion`で指定できるとあります。ローカルエクスポートには、使用するGodotに対応するエクスポートテンプレートが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 確認できたREADME範囲には、MCPクライアントへの具体的な設定手順や起動コマンドが含まれていないため、最短手順は記載できません。

## 変更履歴

- 2026-12-04: 初回登録
