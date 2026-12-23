---
name: "Caldera"
genre: "3d-motion"
url: "https://github.com/gokayfem/caldera"
repo: "gokayfem/caldera"
license: "MIT"
stars: 117
language: "GLSL"
created: "2026-12-20"
updated: "2026-12-20"
forks: 10
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 62566
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2135600689065996403"]
fetched_at: "2026-12-23T17:46:00.571439+00:00"
---

# Caldera

## 出来ること

- READMEによると、単一画像から24種類の再利用可能な表面マテリアルを作成し、各マテリアルにBaseColor、Normal、Height、Roughness、Metallic、AOの6種のマップを用意する。オフラインHTMLビューアではシーン・素材一覧の閲覧や、ライト、凹凸、roughnessの調整ができる。Blender用ライブラリには24素材と144枚のフル解像度テクスチャマップが含まれる。READMEは、深度・反射率・光学特性の絶対値を単一写真から確定できず、マップには実画像の細部と芸術的な構造・色・反応の推定が混在すると説明している。

## 目的・背景

- 浴場のAI生成静止画から手選択した24領域を切り出し、元画像の細部を活かしたタイル可能な素材を作るプロジェクト。READMEの説明では、GLSLで広域照明を抑えながら局所変化をタイル境界にまたがらせ、別パスで高さから接線空間法線とAOを推定する。素材選択とシェーダー設計は手作業。

## 依存関係

- README記載のベイク手順では `requirements.txt` のPython依存関係をインストールする。資料では依存パッケージの内訳までは確認できない。

## 実行条件

- README記載の参照ビルド環境はPython 3.12、動作するデスクトップOpenGL 3.3コンテキスト、Blender 5.2（Apple silicon）。同梱チップを使ったオフラインベイクにはモデルエンドポイントやAPIキーは不要とされる。CPUレンダリングも可能で、ヘッドレスLinuxではXvfbとMesaなどの動作するOpenGLコンテキストが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の銅素材ベイク手順：`git clone https://github.com/gokayfem/caldera.git`、`cd caldera`、`python3 -m venv .venv`、仮想環境を有効化し、`python -m pip install -r requirements.txt`、`python scripts/bake.py 2` を実行する。512pxの簡易ドラフトは `SIZE=512 python scripts/bake.py 2`。READMEは最後のコマンドが `materials/02-hammer` の6枚の銅マップを再生成すると説明している。

## 変更履歴

- 2026-12-23: 初回登録
