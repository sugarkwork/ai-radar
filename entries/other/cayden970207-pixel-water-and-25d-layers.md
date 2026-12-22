---
name: "pixel-water-and-25d-layers"
genre: "other"
url: "https://github.com/cayden970207/pixel-water-and-25d-layers"
repo: "cayden970207/pixel-water-and-25d-layers"
license: "unknown"
flags: ["unverified"]
risk_notes: "README記載の手順・機能・効果は独立検証されておらず、実用性と再現性は未確認です。API上のリポジトリライセンスはunknownですが、READMEはsamplesをCC0 1.0、shaders/scripts/templates等をMITと記載しています。 GitHub APIでライセンスを確認できていません。"
stars: 28
forks: 5
open_issues: 0
size_kb: 7109
language: "Python"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134317842711650651"]
fetched_at: "2026-12-21T17:57:40.089904+00:00"
---

# pixel-water-and-25d-layers

## 出来ること

- 作者は、640×360・2:1の等角ピクセルアート地図を、静的ベース、水、歩行可能領域、奥行き遮蔽の4レイヤーに分け、Godot 4またはWeb Canvas2D向けのシーンにする手法とテンプレートを掲載しています。READMEでは水面シェーダー、歩行可能性・標高・奥行き情報を使う構成も説明されています。これらの機能・効果はREADMEに記載された作者の説明です。

## 目的・背景

- 静止した等角ピクセルアート地図に、水のアニメーション、キャラクターの移動、物体の背後に回る遮蔽表現を加えるためのレイヤー仕様と作業手順を提供します。READMEは、4レイヤーの画像契約とGodot 4用シェーダー・スクリプトの利用例を示しています。

## 依存関係

- READMEのオフラインQA手順ではImageMagick（magick）とPython 3が必要とされています。PIL/FreeTypeへの依存はないとREADMEに記載されています。

## 実行条件

- READMEの例は640×360、2:1の等角ピクセルアート地図を対象とし、Godot 4またはWeb Canvas2D向けと説明されています。掲載されたGodot手順は、Godot 4のSprite2Dにシェーダーやテンプレートスクリプトを設定するものです。対象環境での動作は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのオフラインQA例は、`python3 scripts/pixel_layer_utils.py grid my_map_640.png qa_grid.png`で座標グリッドを作成し、`python3 scripts/pixel_layer_utils.py qa-water my_base_clean_640.png my_water_640.png qa_4frames.png`で水面QA画像を生成、`python3 scripts/qa_walk_depth.py my_base_clean_640.png my_walk_640.png my_depth_640.png qa_walk_depth.png`で歩行可能性・標高・遮蔽を検査します。Godot 4では`shaders/pixel_water_25d.gdshader`を背景Sprite2Dに設定してベース画像とwater_mapを指定し、`shaders/actor_depth_occlude.gdshader`をキャラクター等のSprite2Dに設定してdepth_mapを指定する手順が記載されています。READMEは`templates/scene_layers.gd`と`templates/player_25d.gd`の追加も案内しています。

## 変更履歴

- 2026-12-22: 初回登録
