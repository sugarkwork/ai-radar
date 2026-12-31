---
name: "Godot MCP"
genre: "mcp-server"
url: "https://github.com/sandraschi/godot-mcp"
repo: "sandraschi/godot-mcp"
license: "MIT"
stars: 7
language: "Python"
created: "2026-05-18"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 32
size_kb: 34761
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と手順は一次資料で確認したが、実機での動作や再現性は独立に検証していない。READMEはMITと記載しているが、添付資料ではLICENSE本文を照合していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138643849547239811"]
fetched_at: "2026-12-31T19:24:31.688750+00:00"
---

# Godot MCP

## 出来ること

- Godotのゲームクロックを止め、アナログ・ゲームパッド・マウス入力を注入し、条件成立までフレーム単位で進める機能をREADMEが説明している。`godot_state_digest` はライブのノード状態をJSONで取得する。ほかにシーン操作、STL/GLB/OBJインポート、アニメーションのキーフレーム編集、TileMap/GridMapセル編集、GPUパーティクル、プロファイラー、HTML5エクスポートが記載されている。Game Builderは自然言語からゲームを構成する機能として説明され、LLM計画にはOllamaが必要とされている。

## 目的・背景

- MCPを介してGodot 4を操作し、シーン編集や決定論的プレイテスト、ゲーム生成・エクスポートを行うためのツール群。READMEはGodot 4.4+向けのエンジンブリッジと、ゲーム状態を構造化JSONで読む手段を案内している。

## 依存関係

- README記載の主な要件はPython 3.13+、uv、Bun。エンジンブリッジ機能にはGodot 4.4+が必要。Game BuilderのLLM計画にはOllamaが必要で、Marbleワールド生成用のworldlabs-mcpとシーンインポート用Godot bridgeは任意とされている。

## 実行条件

- Windows PowerShellのクイック手順は `git clone https://github.com/sandraschi/godot-mcp`、`cd godot-mcp`、`just bootstrap`、`just serve`、`just web`。サーバーは10993、ダッシュボードは10992で起動するとREADMEに記載。Godot 4.4+はエンジンブリッジ機能に必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、READMEの手順で依存関係を導入してサーバーとダッシュボードを起動する。決定論的プレイテストではゲームを停止し、入力を注入してフレーム単位に進め、条件成立時の状態を読む。ゲーム生成デモは `just gb-demo "A 2D runner where you collect stars and avoid spikes"`。

## 変更履歴

- 2026-12-31: 初回登録
