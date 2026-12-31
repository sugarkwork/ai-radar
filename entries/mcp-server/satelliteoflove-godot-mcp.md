---
name: "godot-mcp"
genre: "mcp-server"
url: "https://github.com/satelliteoflove/godot-mcp"
repo: "satelliteoflove/godot-mcp"
stars: 207
forks: 27
open_issues: 0
size_kb: 1706
language: "GDScript"
created: "2025-12-21"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 17
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138289030613893601"]
fetched_at: "2026-12-30T23:51:11.116836+00:00"
---

# godot-mcp

## 出来ること

- Godotエディターと実行中のゲームをMCP経由で操作・観察するサーバー。ゲーム時間の固定・ステップ実行・条件待ち、入力注入、実行時状態のJSON取得、シグナルの記録、フレーム単位のプロファイリング、シーンやリソースの確認、アニメーションのトラック・キー編集などを提供するとREADMEに記載されています。READMEは21ツール・86アクションとしています。

## 目的・背景

- READMEでは、エージェントがゲームを実行し、入力を与え、結果を観察して変更を検証できるようにすることを目的として説明しています。機能や検証効果はREADMEの説明であり、ここでは独立した実機検証を示すものではありません。

## 依存関係

- READMEの導入例はMCPクライアント、Node.js 20以上、Godot 4.5以上を示しています。Godotプロジェクトへのアドオン導入と有効化も必要と記載されています。

## 実行条件

- README記載の手順では、MCPクライアントにサーバー設定を追加し、`npx @satelliteoflove/godot-mcp --install-addon /path/to/your/godot/project`でアドオンを導入して、GodotのProject Settings > Pluginsから有効化します。その後、Godotプロジェクトを開いてAIアシスタントを再起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、MCPクライアントへ`@satelliteoflove/godot-mcp`の設定を追加し、対象Godotプロジェクトへアドオンをインストールして有効化します。プロジェクトを開いてAIアシスタントを再起動すると利用を開始できます。

## 変更履歴

- 2026-12-31: 初回登録
