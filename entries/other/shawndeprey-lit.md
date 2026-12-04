---
name: "Lit — Godot 4向け2Dライティングプラグイン"
genre: "other"
url: "https://github.com/shawndeprey/lit"
repo: "shawndeprey/lit"
license: "MIT"
stars: 60
language: "GDScript"
created: "2026-06-22"
updated: "2026-11-26"
forks: 6
open_issues: 12
commits_30d: 56
commit_cadence: "daily"
commits_90d: 100
size_kb: 90217
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2126624644010516857"]
fetched_at: "2026-11-29T01:40:43.842199+00:00"
---

# Lit — Godot 4向け2Dライティングプラグイン

## 出来ること

- Godotの組み込み2Dライトと併用できるライティングプラグインです。READMEではライト数の上限がないこと、Point・Directional・Spot・Lineライト、ソフト／ハードシャドウ、ライトマスク、法線マップとスペキュラ、Blinn–Phong／PBR、20種類以上のポストプロセス効果などを説明しています。これらはREADMEに記載された機能で、独立した実機評価ではありません。

## 目的・背景

- Godot組み込みの2Dライトにあるオブジェクトあたり約15個の上限を解消し、ノードを使うワークフローのまま多数のライトやソフトシャドウを扱うことを目的として説明されています。

## 依存関係

- Godot 4.5以降が必要です。Forward+とMobileをサポートし、CompatibilityはデスクトップOpenGLで動作します。WebとGLES搭載スマートフォンは未対応とREADMEに記載されています。

## 実行条件

- Godotプロジェクトにプラグインを導入して有効化します。Compatibilityでは初回のシェーダーコンパイルが遅くなる場合があります。タイルマップに影を落とさせるには、TileSetのオクルージョンレイヤーでSDF Collisionを有効にする必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GodotのAssetLibでLitを検索してダウンロードし、Project → Project Settings → Pluginsで有効化します。シーンにLitCanvasModulateを追加して暗い色に設定し、LitSprite2Dなどの受光ノードを配置するか、既存ノードをProject → Tools → Make Selected Nodes Litで変換します。LitPointLight2Dを配置し、必要ならShadow Enabledを有効にしてオクルーダーを設定します。

## 変更履歴

- 2026-12-04: 初回登録
