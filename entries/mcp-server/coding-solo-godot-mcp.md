---
name: "Godot MCP"
genre: "mcp-server"
url: "https://github.com/Coding-Solo/godot-mcp"
repo: "Coding-Solo/godot-mcp"
license: "MIT"
stars: 7098
language: "JavaScript"
created: "2025-02-26"
updated: "2026-04-16"
forks: 576
open_issues: 75
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 109
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/unicodef1wn/status/2132701206975795264"]
fetched_at: "2026-12-16T03:42:50.594324+00:00"
---

# Godot MCP

## 出来ること

- Godotエディターの起動、プロジェクトの実行と停止、デバッグ出力の取得、Godotバージョンやプロジェクト情報の取得、シーン管理、Godot 4.4以降のUID管理に対応するとREADMEに記載されている。

## 目的・背景

- MCP経由でAIエージェントがGodotエディターやプロジェクトを操作し、実行時の出力を取得できるようにする。READMEは、このフィードバックループがコード生成やデバッグ支援に役立つと説明している。独立した実機検証は行っていない。

## 依存関係

- README記載の要件はGodot Engine、Node.js 18.0.0以上とnpm、MCP対応AIエージェント。

## 実行条件

- Godotをインストールし、MCP対応クライアントにサーバーを登録する。Godotの自動検出に問題がある場合はGODOT_PATHで実行ファイルの場所を指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `claude mcp add godot -- npx @coding-solo/godot-mcp` を実行し、Claude Codeを再起動する。READMEにはこの手順でGodot MCPのツールが利用可能になると記載されている。

## 変更履歴

- 2026-12-16: 初回登録
