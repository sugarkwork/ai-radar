---
name: "Blender LTX Layout to Render"
genre: "video-gen"
url: "https://github.com/amirmushichge/blender-ltx-layout-to-render"
repo: "amirmushichge/blender-ltx-layout-to-render"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 32589
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136332681273393440"]
fetched_at: "2026-12-25T12:23:32.436776+00:00"
---

# Blender LTX Layout to Render

## 出来ること

- Blenderでグレーの箱を使ったシーンとカメラ移動を作り、レイアウト動画の形状・動きを保ちながら、スタイル画像で指定した見た目の動画を生成する構成。READMEは出力解像度を2048×1152と説明している。

## 目的・背景

- 大きなシーンのモデリングやテクスチャ作成に時間をかける前に、見た目の候補を短時間で確認し、採用する案を選ぶためのワークフローとして紹介されている。所要時間や品質はREADME中の作者による説明で、独立した実測ではない。

## 依存関係

- Blender 4.2以降、ffmpeg、Python 3.9以降（標準ライブラリのみ）が必要。LTX処理にはComfy CloudのCOMFY_CLOUD_API_KEY、スタイル画像生成にはGEMINI_API_KEY（Nano Banana）または画像を編集できる任意の画像モデルが必要とREADMEに記載されている。

## 実行条件

- README記載のモデル構成は、LightricksのLTX-2.5とLayout to Render IC-LoRAをComfy Cloudで実行するもの。READMEはLTXモデルの利用条件についてモデルライセンスを確認するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. エージェントにリポジトリのSKILL.mdを読ませ、作りたい5秒ショットと見た目を指定する。手動の場合は、Blenderでexamples/blockout_example.pyを実行してシーンを保存する。2. scripts/render_layout.pyでレイアウト動画をレンダリングする。3. scripts/styleframe.pyで最初のフレームをスタイル画像にする。4. scripts/ltx_layout_to_render.pyにスタイル画像、レイアウト動画、プロンプトを渡して出力する。READMEには各コマンド例がある。

## 変更履歴

- 2026-12-25: 初回登録
