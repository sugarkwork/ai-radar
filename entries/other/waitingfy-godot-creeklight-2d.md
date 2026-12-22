---
name: "Creeklight 2D"
genre: "other"
url: "https://github.com/waitingfy/godot-creeklight-2d"
repo: "waitingfy/godot-creeklight-2d"
license: "unknown"
stars: 24
language: "GDScript"
created: "2026-12-14"
updated: "2026-12-14"
forks: 7
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1964
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。利用条件はREADMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134091352346616001"]
fetched_at: "2026-12-22T22:38:54.616227+00:00"
---

# Creeklight 2D

## 出来ること

- Godot 4.6でPath2Dを使って川筋を描き、ベジェハンドルで形状を調整し、経路に沿って幅を変えられる。流れは既定で経路の始点から終点へ進み、負のFlow Speedで逆向きにできる。クリックによる水しぶき・波紋、点が川内かの判定、指定位置の流れ取得を備える。READMEは、流速推定を浮遊物体の移動に利用できると説明している。障害物、洪水、浮力、衝突は別途ゲームロジックが必要。

## 目的・背景

- READMEは、Godotの2Dシーンに川を描画し、曲線形状・幅・流速・水面効果を調整する用途を示す。1ノードにつき連続した開曲線を1本使う。急な曲がりでは帯が重なることがあり、その場合は幅を狭めるか曲がりを緩やかにする。

## 依存関係

- 公式READMEで確認できる実行時ファイルはaddons/river_2d内のスクリプト、シェーダー、データテクスチャと、選択的エクスポート時に含める必要がある同梱PNG 2点。外部依存の記載はない。

## 実行条件

- Godot 4.6。既存プロジェクトではaddons/river_2dをaddonsディレクトリへコピーし、plugin.cfgの存在を確認してから、Project Settings → PluginsでCreeklight 2Dを有効化する。デモはproject.godotをGodot 4.6で読み込み、F5で実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存プロジェクトではREADMEの手順に従い、addons/river_2dをコピーしてプラグインを有効化し、2DシーンにRiver2Dノードを追加する。曲線ツールで経路を編集し、InspectorのRiver Width、Width Profile、Flow Speedなどを調整する。GDScriptではRiverをpreloadしてRiver.new()からノードを追加し、set_points()でローカル座標の点を設定する。READMEの例はマウス位置をグローバル座標で取得し、contains_point()が真ならsplash()とflow_at()を呼び出す。

## 変更履歴

- 2026-12-22: 初回登録
