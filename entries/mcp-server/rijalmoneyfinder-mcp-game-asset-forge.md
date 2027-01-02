---
name: "MCP Game Asset Forge"
genre: "mcp-server"
url: "https://github.com/Rijalmoneyfinder/mcp-game-asset-forge"
repo: "Rijalmoneyfinder/mcp-game-asset-forge"
license: "unknown"
stars: 69
language: "HTML"
created: "2026-10-22"
updated: "2027-01-01"
forks: 2
open_issues: 0
commits_30d: 93
commit_cadence: "daily"
commits_90d: 100
size_kb: 1075
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できません。GripForge APIキーが必要です。生成物の品質や実用性は独立に検証されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130218327502897283"]
fetched_at: "2027-01-02T01:40:26.152356+00:00"
---

# MCP Game Asset Forge

## 出来ること

- READMEでは、MCPクライアントからキャラクター生成、アニメーションクリップ適用・リターゲット、小道具の装着、シームレステクスチャ、地形・マップ、VFX、HUD、ゲームキットの生成や組み立てを行うサーバーと説明されています。小道具装着ではボーンに対するバインド情報やUnity・Godot・Three.js向けスニペットを返し、任意でattached.glbを書き出せるとしています。生成物は検索可能なLibraryに保存され、再利用できます。これらはREADMEの説明であり、独立実測ではありません。

## 目的・背景

- AIエージェントがチャット欄ではなくゲームプロジェクトのリポジトリへアセットを届けるためのMCPサーバーとして紹介されています。

## 依存関係

- Python 3系、MCP対応クライアント、GripForge APIキーが必要とされています。エンジンの導入は生成には不要で、生成物をプロジェクトへ取り込む場合に応じてUnity、Godot、Unreal、Three.jsを利用します。

## 実行条件

- MCPクライアントからstdioまたはstreamable HTTPで接続します。ローカル起動設定例は `python -m mcp_server` です。リモート対応クライアントではホストされたエンドポイントを指定する構成も記載されています。APIキーはツール呼び出しの認証に使われます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアントのサーバー設定に `command: python`、`args: ["-m", "mcp_server"]`、環境変数 `GRIPFORGE_API_KEY` を設定して接続します。小道具装着は `character_id`、`prop_id`、`style` を指定し、GLBが必要なら `export_glb: true` を指定する例がREADMEにあります。

## 変更履歴

- 2027-01-02: 初回登録
