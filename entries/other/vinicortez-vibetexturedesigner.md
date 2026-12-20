---
name: "VibeTextureDesigner"
genre: "other"
url: "https://github.com/ViniCortez/VibeTextureDesigner"
flags: ["unverified"]
risk_notes: "依存パッケージの詳細と完全なインストール手順は取得範囲では確認できない。品質やチェック結果は作者の報告に基づき、独立検証は未実施。"
repo: "ViniCortez/VibeTextureDesigner"
stars: 16
forks: 0
open_issues: 0
size_kb: 45666
language: "Python"
created: "2026-12-13"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 31
commits_90d: 31
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/CY160909/status/2134639634462257578"]
fetched_at: "2026-12-20T21:49:12.962260+00:00"
---

# VibeTextureDesigner

## 出来ること

- 3Dモデルに対し、JSONレシピで素材レイヤーとマスクを指定し、ベースカラー、粗さ、金属度、16ビット高さ、OpenGL法線、ORMマップを生成する。READMEではターンテーブルGIFのプレビューも紹介している。

## 目的・背景

- メッシュの稜線、凹部、高さ、上向き面などを利用し、摩耗や汚れの配置を素材と物体の用途に合わせる。作者はスキャン素材との比較や参照画像からのレシピ作成方法も説明している。

## 依存関係

- READMEはRust 1.85以上、Python 3.11以上、Blender 4.2以上を掲示している。個別のPythonパッケージ要件は取得範囲では不明。

## 実行条件

- Blenderでメッシュ由来のマップをベイクし、レシピを合成する構成。READMEによればベイクからプレビューまでヘッドレス実行できる。OSの対応範囲は取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderの tools/blender/bake_mesh_maps.py で法線、位置、曲率、AO、素材IDをベイクする。
2. 物体の用途を踏まえ、素材レイヤーとマスクをJSONレシピに記述する。
3. tools/layer_composite.py で各マップを合成する。
4. vtd tiling check で繰り返しを確認し、必要に応じて tools/map_stats.py で参照スキャンと比較する。
5. tools/blender/render_preview.py でプレビューを生成する。作例の再構築手順は examples/ を参照。

## 変更履歴

- 2026-12-20: 初回登録
