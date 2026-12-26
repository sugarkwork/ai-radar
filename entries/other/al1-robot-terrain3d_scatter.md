---
name: "Terrain3D Scatter"
genre: "other"
url: "https://github.com/aL1-robot/terrain3d_scatter"
repo: "aL1-robot/terrain3d_scatter"
license: "MIT"
stars: 184
language: "C++"
created: "2026-11-29"
updated: "2026-12-26"
forks: 20
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8868
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく機能・手順で、実機での動作や実用性は独立確認していない。Godot 4.7以降、Terrain3D 1.1.0が要件。ビルド済みライブラリはWindows x86_64とLinux x86_64向けで、macOS用は未提供。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132324703427596704"]
fetched_at: "2026-12-26T19:24:18.537576+00:00"
---

# Terrain3D Scatter

## 出来ること

- Terrain3Dのheight/control mapを直接読み、レイキャストなしで32mセル単位にワーカースレッド上で配置を生成する。密度・傾斜・高さ・テクスチャ・ノイズのフィルター、レイヤー間の回避・誘引、メッシュの簡略LODとベイク済みimpostor、エリア別プロファイル、編集・スカルプト・ペイント後の更新、葉のレイヤー別bend/flutterとエリア別の風向・強さ・gust設定を備えるとREADMEは説明する。結果をTerrain3Dのインスタンサーストレージに保存し、実行時scatterノードなしで使える構成も説明されている。

## 目的・背景

- Terrain3D上の植生などの配置、地形編集、道路・河川生成をGodotエディター内で扱うTerrain3D向けGDExtension。READMEでは道路・河川機能のうち河川シミュレーションと地形形成をexperimentalと記載している。

## 依存関係

- Godot 4.7以降とTerrain3D 1.1.0が必要。Terrain3Dを先に導入し、GitHub Releasesからterrain3d_scatter-<version>.zipを取得して、アーカイブ内のaddons/terrain3d_scatterをプロジェクトのaddons/へ置く。GitHubのCode > Download ZIPはソースのみでGodotでは読み込めない。

## 実行条件

- README記載のビルド済み対応プラットフォームはWindows x86_64とLinux x86_64。macOS用のビルド済みライブラリはない。河川水シェーダーはForward+またはMobileレンダラーが必要で、それ以外の機能は任意のレンダラーで動くとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Terrain3Dを導入し、Releasesのアーカイブからaddons/terrain3d_scatterをプロジェクトのaddons/へコピーしてGodotエディターを再起動する。Terrain3DノードのあるシーンにTerrainScatterノードを追加すると、terrain_path、初期TerrainArea、Trees/Rocks/Grassのスタータープロファイルが設定される。レイヤーやプロファイルを調整し、必要に応じてツールバーのScatter allで再生成する。Terrain3Dデータを保存するとインスタンスが地形リージョンデータに保存される。

## 変更履歴

- 2026-12-26: 初回登録
