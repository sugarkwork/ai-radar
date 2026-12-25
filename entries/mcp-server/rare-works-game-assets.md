---
name: "game-assets"
genre: "mcp-server"
url: "https://github.com/Rare-Works/game-assets"
repo: "Rare-Works/game-assets"
license: "MIT"
stars: 22
language: "Python"
created: "2026-12-19"
updated: "2026-12-25"
forks: 2
open_issues: 5
commits_30d: 81
commit_cadence: "daily"
commits_90d: 81
size_kb: 12719
archived: false
flags: ["unverified"]
risk_notes: "READMEでは対応素材元や各エディタ拡張の機能を作者が説明している。素材の個別ライセンス条件は素材ごとに確認が必要。実機での動作および作者が述べる効果は独立検証していない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Maxdkhye/status/2136343543908302900"]
fetched_at: "2026-12-25T12:15:34.759687+00:00"
---

# game-assets

## 出来ること

- AIエージェントがゲーム用アート素材を検索し、候補を表示して、選んだ素材をプロジェクトに配置するMCPサーバー。READMEには3Dモデル、スプライト、タイルセット、テクスチャ、UI、音声などの素材を扱うと記載されている。配置素材のライセンスと出典を記録し、完成素材への置き換え時にも同じパスを使えると作者は説明している。Blender 4.2以降向けアドオンも案内されている。

## 目的・背景

- ゲーム制作で利用できる既存素材を見つけ、出典とライセンスを追跡しながらプロジェクトに導入するためのツール。READMEによると、検索元の大半はAPIキーなしで利用できるが、Poly PizzaとSketchfabには各自のキーが必要。

## 依存関係

- MCPサーバーの基本セットアップにはuvとPython 3.12以降が必要。Blender、Godot、Unity等の連携はそれぞれのバージョン要件と拡張機能の導入が必要。Blenderは、画像のない3D素材のプレビュー生成やFBX/OBJからGLBへの変換にも任意で利用できるとREADMEに記載されている。

## 実行条件

- Codexでは`~/.codex/config.toml`にMCPサーバーとして`uvx game-assets@latest`を設定する例がある。Claude Codeでは`claude mcp add game-assets -- uvx game-assets@latest`を実行する。素材をブラウズするCLI例は`uvx game-assets browse --project . --engine godot`。BlenderアドオンはBlender 4.2以降、GodotアドオンはGodot 4.2以降、Unityは2022.3以降と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvとPython 3.12以降を用意し、対象AIクライアントのMCP設定に`uvx game-assets@latest`を登録する。Claude Codeの場合は`claude mcp add game-assets -- uvx game-assets@latest`を実行。CLIで閲覧する場合はゲームプロジェクト内から`uvx game-assets browse --project . --engine godot`を実行する。Blender単体で使う場合はREADME記載のBlender用ZIPを導入し、3DビューのサイドバーからGame Assetsを開く。

## 変更履歴

- 2026-12-25: 初回登録
