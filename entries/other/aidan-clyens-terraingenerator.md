---
name: "Procedural Terrain Generator"
genre: "other"
url: "https://github.com/aidan-clyens/TerrainGenerator"
repo: "aidan-clyens/TerrainGenerator"
license: "GPL-3.0"
stars: 143
language: "C#"
created: "2020-10-10"
updated: "2026-10-10"
forks: 20
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 77105
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120184713931362539"]
fetched_at: "2026-11-30T00:13:40.346173+00:00"
---

# Procedural Terrain Generator

## 出来ること

- READMEによると、ランダムノイズを使った地形メッシュと水面メッシュの生成、シーン内へのオブジェクトのランダム配置ができる。地形設定のランダム化、生成した地形の保存・読み込みにも対応する。

## 目的・背景

- Unityプロジェクト内で、ノイズや物理シミュレーション、オブジェクト配置、マテリアル、テクスチャ、色を使って地形を作成するツール。

## 依存関係

- Unityプロジェクトで利用する。サンプルのマテリアルとシェーダーを使う場合は、Universal Render PipelineとShaderGraphが必要。URPの設定ではDepth TextureとOpaque Textureを有効にする手順が記載されている。

## 実行条件

- READMEはUnity 6.6対応を記載している。Mesh Colliderを使う独自モデルでは、モデルのImport SettingsでRead/Writeを有効にするよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 空のUnity 3Dプロジェクトを作成する。2. プロジェクトのAssetsフォルダーで `git clone https://github.com/aidan-clyens/TerrainGenerator.git` を実行する。3. シーンにTerrainGenerator prefabを追加し、設定と地形・水のマテリアルを指定する。4. 「Generate」をクリックして地形を生成する。

## 変更履歴

- 2026-12-04: 初回登録
