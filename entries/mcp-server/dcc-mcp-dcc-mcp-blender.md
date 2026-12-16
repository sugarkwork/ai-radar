---
name: "DCC Buddy for Blender"
genre: "mcp-server"
url: "https://github.com/dcc-mcp/dcc-mcp-blender"
flags: ["unverified"]
risk_notes: "投稿にある「200以上のツール」、Claude Desktop対応、独自スキルフォルダーの追加方法は、添付READMEで確認できなかった。"
repo: "dcc-mcp/dcc-mcp-blender"
stars: 86
forks: 18
open_issues: 14
size_kb: 27393
language: "Python"
created: "2026-04-12"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 50
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/dextune/status/2133011729760039085"]
fetched_at: "2026-12-16T21:36:07.592934+00:00"
---

# DCC Buddy for Blender

## 出来ること

- 公式READMEによると、Blender内で動作するアドオンを通じて、MCP対応クライアントからメッシュ編集、マテリアル設定、シーンのレンダリングを行える。READMEにはBlenderのシーンを調べるエージェントへの依頼例もある。

## 目的・背景

- BlenderをMCP経由でAIエージェントから操作するためのアドオン。READMEは、ホスト別アダプターの一つであり、アドオン内にMCPサーバーを組み込むと説明している。

## 依存関係

- READMEの依存バッジにはdcc-mcp-coreのバージョン要件「>=0.22.2」が記載されている。

## 実行条件

- READMEではアドオンがBlender内で動作すると説明され、Blender CI対象として4.5 LTSと5.2が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHub Releaseからプラットフォーム別ZIPを取得し、Blenderの「Preferences → Get Extensions → Install from Disk」でインストールする。Blenderを起動してアダプターを有効にし、`dccmcp list`を実行する。一覧に`dcc_type=blender`が含まれることを確認してから、エージェントに「Use dcc-mcp to inspect the current Blender scene.」と依頼する。

## 変更履歴

- 2026-12-16: 初回登録
