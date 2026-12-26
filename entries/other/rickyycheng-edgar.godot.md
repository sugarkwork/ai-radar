---
name: "Edgar.Godot"
genre: "other"
url: "https://github.com/RickyYCheng/Edgar.Godot"
repo: "RickyYCheng/Edgar.Godot"
license: "MIT"
stars: 29
language: "GDScript"
created: "2025-02-28"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 87
commit_cadence: "daily"
commits_90d: 87
size_kb: 7643
archived: false
flags: ["unverified"]
risk_notes: "投稿はGodotの対応版を記載していない。READMEでは例をGodot 4.8で開くよう案内している。投稿にある「プラグイン支持」の説明は作者資料の記載に基づくもので、ここでは独立した動作確認をしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2136507240391827892"]
fetched_at: "2026-12-26T02:24:56.076332+00:00"
---

# Edgar.Godot

## 出来ること

- 部屋グラフで接続関係を定義し、手作りの部屋テンプレートから異なるレイアウトを生成する。READMEによると、seedを変えても設計した接続・分岐・ショートカットは保たれる。2D描画にはEdgarRenderer2Dを使ってGodotまたはTiledのテンプレートをTileMapLayerへ配置できる。3Dでは生成結果をXZ平面に写し、部屋に対応するNode3Dシーンを独自rendererで配置する。部屋のストリーミング、fog of war、ミニマップ、マルチプレイヤーでの視界共有の例と説明もある。

## 目的・背景

- 部屋の接続関係と部屋の形状・ドア・内容を分けて扱い、設計した経路を維持しながらレイアウトを変えるためのGodot向けプロシージャルレベル生成器。生成器は部屋の位置、輪郭、変換、ドア接続を返し、描画方法は利用側が選ぶ。

## 依存関係

- GDScript版は標準Godotで動作するとREADMEに記載。C#版にはGodot .NETが必要。任意のC++ kernelは別途ビルドする。

## 実行条件

- READMEは例をGodot 4.8で開き、F5で起動する手順を案内している。GDScript版はGodot Asset Library、Godot Asset StoreまたはGitHubのlatest releaseから導入し、Project Settings → Pluginsで有効化する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Godotの「Project → Tools → Create Edgar Room Template Scene 2D」で部屋テンプレートを作り、colにTileSetを設定して床を描く。lnkで境界を指定し、向かい合う壁にドアを追加して保存する。
2. Edgarで新しい.edgar-graphを作成し、Add templateでテンプレートをレイヤーに登録する。Level Properties → Repeat DefaultをAllowRepeatに設定し、部屋を2つ追加してポート間を接続、保存する。
3. シーンにEdgarRenderer2Dとcolという名前のTileMapLayerを追加し、同じTileSetを割り当てる。Levelにグラフを設定し、Tile Map Layersにcolを追加してGenerate On Readyを有効にする。

## 変更履歴

- 2026-12-26: 初回登録
