---
name: "Blender AI Plugin"
genre: "agent-framework"
url: "https://github.com/proyecto26/blender-ai-plugin"
repo: "proyecto26/blender-ai-plugin"
stars: 16
forks: 1
open_issues: 0
size_kb: 17185
language: "Python"
created: "2026-10-27"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138213528427167776"]
fetched_at: "2026-12-30T11:31:39.003154+00:00"
---

# Blender AI Plugin

## 出来ること

- READMEによると、Blender Lab MCPを通じてモデリング、UV展開、マテリアル、ライティング、検証、ゲームエンジン向け書き出しを行うエージェント用スキルとbpyスクリプトを収録。例としてベベル、Geometry Nodesによる散布、PBRマテリアル設定、UV確認、マップ焼き込み、トポロジー・リグ検査、ターンテーブル撮影、Unreal・Unity・Godot向け書き出しを挙げている。これらの機能やテスト状況はREADMEでの作者側の説明。

## 目的・背景

- ゲーム用アセット制作の工程を、依頼内容に合わせてスキル選択・実行し、段階ごとにシーンや表示結果を確認するワークフローとしてまとめたリポジトリ。READMEは、各工程の後にビューポート画像を取得して依頼内容と照合すると説明している。

## 依存関係

- README記載の基本構成は、Blender 5.2以上、Blender Lab MCP serverアドオン、対応するAgent Pluginsクライアント。Claude Code、Codex、Agent Pluginsクライアントでの利用方法が案内されている。スキル導入にはnpx skillsを使う方法も記載。

## 実行条件

- READMEの手順では、BlenderにBlender Lab MCPアドオンを導入して起動し、エージェント側にMCPサーバーを登録して接続する。プラグインはCLI導入、Claude CodeまたはCodexのプラグイン導入、リポジトリのコピー等から選ぶ。READMEはスクリプトがBlender 5.2 LTSでテスト済みと述べているが、この記述は独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender 5.2以上とBlender Lab MCP serverアドオンを導入する。2. README記載のコマンド等でエージェントにMCPサーバーを登録し、Blender側でアドオンを起動する。3. `npx skills add proyecto26/blender-ai-plugin`、各クライアントのプラグイン導入コマンド、またはリポジトリのコピーでスキルを導入する。4. 例として、ゲーム用アセットの形状・ポリゴン数・PBR指定とターンテーブル表示を依頼する。

## 変更履歴

- 2026-12-30: 初回登録
