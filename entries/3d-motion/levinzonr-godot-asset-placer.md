---
name: "Godot Asset Placer"
genre: "3d-motion"
url: "https://github.com/levinzonr/godot-asset-placer"
repo: "levinzonr/godot-asset-placer"
stars: 272
forks: 18
open_issues: 10
size_kb: 69512
language: "GDScript"
created: "2025-07-19"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 15
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123483948084768847"]
fetched_at: "2026-12-25T04:46:08.767849+00:00"
---

# Godot Asset Placer

## 出来ること

- READMEによると、3D素材を地表・平面・Terrain3D上に配置できる。ブラシで密度やサイズを調整しながら連続配置でき、回転・スケールのランダム化にも対応する。Individual Sceneは各シーンのノードや衝突・アニメーションを保持し、MultiMeshは対応するメッシュをまとめて反復配置する。

## 目的・背景

- 大規模な3Dシーンで素材を素早く配置・管理するGodotエディタープラグイン。READMEでは、静的な反復景観と個別編集や物理処理が必要な素材に応じて配置方式を選ぶ用途を示している。

## 依存関係

- Godotエディター用。Terrain3Dへの配置にはTerrain3Dノードが必要。通常のSurface Collisionsでは衝突オブジェクトが必要となる。

## 実行条件

- READMEの対応バッジはGodot 4.3、4.4、4.5、4.6。インスタンシング方式の選択は1.7.0以降。OS固有の条件は添付READMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releases等から入手し、addons/asset_placerをGodotプロジェクトのaddons配下に配置する。Asset StoreとAsset Libraryでは自動配置される。2. Project → Project Settings → PluginsでAsset Placerを有効化する。3. Foldersタブで素材フォルダーを追加する。4. 3DツールバーでAsset Placerを有効化し、Placement OptionsでIndividual SceneまたはMultiMeshを選ぶ。5. 配置モードはQで切り替え、対象面に配置する。

## 変更履歴

- 2026-12-25: 初回登録
