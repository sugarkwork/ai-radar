---
name: "Unreal Agent Harness"
genre: "agent-framework"
url: "https://github.com/per-simmons/unreal-agent-harness"
repo: "per-simmons/unreal-agent-harness"
license: "unknown"
stars: 224
language: "Python"
created: "2026-06-22"
updated: "2026-06-24"
forks: 35
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 374
archived: false
flags: ["unverified"]
risk_notes: "READMEでは実験的なAIツールにセットアップ作業が必要と説明されています。リポジトリのライセンスは確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125847019357098329"]
fetched_at: "2026-12-30T14:07:17.995024+00:00"
---

# Unreal Agent Harness

## 出来ること

- Claude CodeからUnreal Engineを操作し、シーンを構築してビューポート画像を取得・確認するループを行う。READMEでは、Cesium Google 3D Tilesを使った実在都市の表示、PCGによるプロシージャル都市、プレイ可能キャラクターの配置などを紹介している。これらはREADMEに記載された作者側の説明で、独立した実機検証を示すものではない。

## 目的・背景

- Unreal EditorをAIエージェントから操作し、画面確認、エラー確認、修正を繰り返して3Dシーンを作るためのハーネスと手順を提供する。

## 依存関係

- README記載の主な前提はUnreal Engine 5.8、Claude Code、公式Unreal MCPプラグイン、Python 3。refdiffにはImageMagickが必要。Blenderはモデリング用ジョブを使う場合に限り必要とされている。

## 実行条件

- READMEではmacOS（Apple Silicon、NaniteにはM2以降）またはWindowsを挙げている。Unreal Engine 5.8を導入し、MCPプラグインと自動起動サーバーを有効化してClaude Codeを接続する。シーン変更は同じEditorとゲームスレッドを共有するため、同時に複数実行せず直列化する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Unreal Engine 5.8などをセットアップし、MCPプラグインとサーバーを有効化してClaude Codeを接続する。
2. `SceneTools.get_current_level`で接続を確認する。
3. `mcp__unreal__call_tool`から`SceneTools.add_to_scene_from_asset`を呼び、最初のオブジェクトを配置する。
4. `EditorAppToolset.CaptureViewport`で撮影し、`python3 ue_qa.py decode`でPNGとJSONに変換する。
5. 上面・目線・プレイヤー視点で確認し、必要に応じて修正を繰り返す。

## 変更履歴

- 2026-12-30: 初回登録
