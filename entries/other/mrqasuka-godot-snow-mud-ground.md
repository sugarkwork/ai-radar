---
name: "Snow Mud Lab"
genre: "other"
url: "https://github.com/mrqasuka/godot-snow-mud-ground"
repo: "mrqasuka/godot-snow-mud-ground"
license: "MIT"
stars: 16
language: "GDShader"
created: "2026-12-24"
updated: "2026-12-24"
forks: 4
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2604
archived: false
flags: ["unverified"]
risk_notes: "READMEの動作確認はWindows 11・NVIDIA RTX 4080 SUPER・Forward+の1台のみ。地面は平面で、Compatibilityでは飛沫が表示されないなど既知の制限あり。コードはMIT、同梱アセットはCC0とREADMEに記載。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138122913094275125"]
fetched_at: "2026-12-30T06:36:27.031317+00:00"
---

# Snow Mud Lab

## 出来ること

- 雪と泥が混在する平面地面に、キャラクターの足跡を残すGodot用アドオン。デモには三人称キャラクター、降雪、水たまりの波紋と飛沫、キャラクターの身体に付着する雪・泥が含まれる。足跡のブートトレッド表示は新しい64個まで。

## 目的・背景

- READMEでは、歩いた人の足跡を保持する雪・泥地面として説明されている。

## 依存関係

- README記載のデモ実行要件はGodot 4.8。アドオンの地面はForward+とMobileレンダラーで動作し、Compatibilityでは単発パーティクルを発生できないため飛沫が表示されない。

## 実行条件

- デモはREADME記載の環境でWindows 11、NVIDIA RTX 4080 SUPER、Forward+のみテスト。地面は平面で、斜面や丘はない。地面ノードは回転・拡縮せず、1シーンにつき1つ使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `addons/snow_mud_ground/`をプロジェクトの`addons/`へコピーする（有効化するプラグインはない）。2. `snow_mud_ground.tscn`をシーンへ追加し、InspectorでFocusにキャラクター、SunにDirectionalLight3Dを設定する。3. キャラクターを地面ノードの高さに置く。4. キャラクターにFootprintEmitterを追加してSkeletonを設定する。Godotのhumanoid骨名でない場合はBones欄も設定し、レストポーズで足裏が地面につくようにする。飛沫は`character/step_effects.tscn`を追加してFootprintsを設定。身体への雪・泥付着はBodyWeatheringを追加してFootprintsを設定し、humanoid骨名を用意する。スケルトンを使わない場合は地面の`add_footprint(position, forward, is_right)`を直接呼ぶ。

## 変更履歴

- 2026-12-30: 初回登録
