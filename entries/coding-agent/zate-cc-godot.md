---
name: "Godot Development Plugin for Claude Code"
genre: "coding-agent"
url: "https://github.com/Zate/cc-godot"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEのマーケットプレイスURLとGodot MCP ServerのリポジトリURLに「your-username」等のプレースホルダーが含まれ、実際の配布先を特定できない。READMEはMIT Licenseと記載するが、LICENSE本文は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "Zate/cc-godot"
stars: 24
forks: 8
open_issues: 1
size_kb: 81
language: "Shell"
created: "2025-11-08"
updated: "2025-11-09"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134106946256994538"]
fetched_at: "2026-12-22T16:20:25.462908+00:00"
---

# Godot Development Plugin for Claude Code

## 出来ること

- READMEでは、Godot向けのClaude Codeプラグインとして、`/gd:setup`、`/gd:init-game`、`/gd:run`、`/gd:stop`コマンド、ゲーム企画エージェント、Godot向けスキル、起動時の環境検証、Godot MCP Server連携を紹介している。これらはREADMEの説明であり、実機での動作は未確認。

## 目的・背景

- READMEは、Claude CodeでGodotゲーム開発を支援するプラグインとして説明している。ゲームの計画、プロジェクト初期化、環境設定、実行テストなどのワークフローを提供するとしている。

## 依存関係

- READMEに記載された前提条件はGodot Engine 4.5.1以降、Node.js 18以降、Godot MCP Server。READMEの例ではGodot MCP Serverをcloneし、`npm install`と`npm run build`を実行する。実際の配布先URLはプレースホルダーのため特定できない。

## 実行条件

- READMEの手順では、GodotプロジェクトをClaude Codeで開き、`/gd:setup`を実行して環境を設定する。MCP設定の変更を反映するためClaude Codeの再起動が必要と記載されている。Godot MCP Serverは`~/projects/godot-mcp/build/index.js`にある想定で、Godotのパスは`GODOT_PATH`で指定できるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1. Godot MCP Serverをcloneし、`npm install`、`npm run build`を実行。2. Claude Codeでマーケットプレイスを追加し、`/plugin install gd@godot-gamedev`を実行。3. Godotプロジェクトで`claude .`を起動。4. `/gd:setup`を実行。5. Claude Codeを再起動。必要に応じて`/gd:init-game`でゲームを初期化し、`/gd:run`で起動、`/gd:stop`で停止する。マーケットプレイス追加先とMCP ServerのURLはREADME内でプレースホルダーになっている。

## 変更履歴

- 2026-12-22: 初回登録
