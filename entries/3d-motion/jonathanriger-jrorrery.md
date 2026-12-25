---
name: "JR Orrery"
genre: "3d-motion"
url: "https://github.com/JonathanRiger/JrOrrery"
repo: "JonathanRiger/JrOrrery"
stars: 4
forks: 0
open_issues: 0
size_kb: 2621
language: "GDScript"
created: "2026-11-10"
updated: "2026-11-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 13
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123623897341833217"]
fetched_at: "2026-12-25T08:23:38.303512+00:00"
---

# JR Orrery

## 出来ること

- ケプラー軌道を指定するJrRailOrbiter、重力や推力を扱うJrBallisticOrbiter、表示位置を同期するJrOrbiter2D・JrOrbiter3Dを提供する。READMEでは衛星の階層化、連星、複数天体の重力、GPUによる並列計算とCPUへの切り替えを説明している。

## 目的・背景

- 天文規模の距離を扱う物理シミュレーションとGodotの表示座標を分離する。position_scaleで軌道位置を縮尺変換し、表示用のメッシュやスプライトの大きさは個別に設定できる。perspective_nodeで選択した天体を原点に置く方式も説明されている。

## 依存関係

- READMEが対象とするのはGodot 4.7以降。GPU計算にはGLSL compute shaderを使用すると著者は説明している。headlessまたはCompatibilityビルドではCPUソルバーに自動切り替えするとされる。

## 実行条件

- Godot 4.7以降でプラグインを有効化すると、Create New Nodeから専用ノードを追加できるとREADMEに記載されている。距離・時間・質量には実単位または整合した独自単位を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プラグインを有効化し、JrOrbitDriverを追加する。
2. 距離単位をKilometersに設定し、時間・質量の単位も指定する。
3. JrRailOrbiterで天体の軌道を構成し、必要に応じてsync_motion_to_gravityを有効にする。
4. JrOrbiter3Dで対象を追従させ、position_scaleを0.001に設定する。2D地図にはJrOrbiter2Dを使う。
5. JrOrbitDriverのperspective_nodeに基準天体を指定する。READMEにはdemo_real_scale_leo.tscnの設定例もある。

## 変更履歴

- 2026-12-25: 初回登録
