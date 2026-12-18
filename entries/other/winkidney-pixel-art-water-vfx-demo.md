---
name: "Pixel Art Water VFX Demo"
genre: "other"
url: "https://github.com/winkidney/pixel-art-water-vfx-demo"
repo: "winkidney/pixel-art-water-vfx-demo"
license: "MIT"
stars: 105
language: "Python"
created: "2026-11-01"
updated: "2026-12-06"
forks: 26
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 9
size_kb: 385107
archived: false
flags: []
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
risk_notes: ""
sources: ["https://x.com/dextune/status/2121928702300770674"]
fetched_at: "2026-12-18T21:09:46.023365+00:00"
---

# Pixel Art Water VFX Demo

## 出来ること

- Godot 4で動く、昼夜のシーンを備えたピクセルアート水表現のデモ。海床の深浅表現、屈折、水中焦散、岸辺の泡、操作による波紋、キャラクターの浸没・水中の色味・反射などを含む。158項目の実行中パラメータを調整でき、名前付きプリセットとJSONのインポート・エクスポートに対応する。READMEは、これらを480×320の2D視点、最近傍サンプリング、整数倍拡大による視覚表現と説明している。

## 目的・背景

- 水面の視覚効果を実行中に調整しながら確認できるデモ。READMEには、効果の実装説明、実験の振り返り、素材の出典、検証記録への案内がある。

## 依存関係

- デモの実行に必要なのはGodot。Pythonは素材処理、文書生成、チェック用の任意ツールとして記載されている。動画の音声ツールは制作ディレクトリに分離されている。

## 実行条件

- README記載の検証環境はGodot 4.7.2、Compatibilityレンダラー。生成済みのテクスチャと技術マスクが同梱され、Godot以外は実行に必要ない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、Godotで`demo/project.godot`をインポートする。
2. テクスチャとシェーダーのインポート完了を待ち、F5で実行する。

またはリポジトリのルートで`godot --path demo --editor`を実行してから、`godot --path demo`で起動する。READMEによると、起動後は自動で漫遊し、移動キーまたはシーンのクリックで操作でき、右上から昼夜を切り替えられる。

## 変更履歴

- 2026-12-18: 初回登録
