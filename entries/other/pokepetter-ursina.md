---
name: "Ursina"
genre: "other"
url: "https://github.com/pokepetter/ursina"
repo: "pokepetter/ursina"
license: "MIT"
stars: 2627
language: "Python"
created: "2017-07-19"
updated: "2026-12-08"
forks: 362
open_issues: 48
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 57
size_kb: 31768
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/dextune/status/2121687108133831076"]
fetched_at: "2026-12-16T03:49:47.058212+00:00"
---

# Ursina

## 出来ること

- Pythonで2D・3Dゲームを作るためのエンジン／フレームワーク。READMEには3Dレベルエディター、Cylinder・Quad・Terrainなどのプロシージャルモデル、Draggable・Slider・SpriteなどのPrefab、Minecraft Cloneなどのサンプルが記載されています。

## 目的・背景

- READMEでは、使いやすいPython向けゲームエンジン／フレームワークとして紹介されています。

## 依存関係

- README記載の依存関係はPython 3.10以降とPanda3Dです。Pillow（テクスチャ操作）、psd-tools（PSD変換）、Blender（.blend変換）、pyperclip（コピー／貼り付け）も列挙されています。追加依存の導入方法として `pip install ursina[extras]` が案内されています。

## 実行条件

- Python 3.10以降が必要です。READMEは通常の導入方法として `pip install ursina` を案内しています。特定バージョンのPythonを使う場合は `python3.xx -m pip install ursina` としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以降を用意します。
2. `pip install ursina` を実行します。
3. `.py` ファイルに `from ursina import *`、`app = Ursina()`、ゲームのEntityや処理を記述し、最後に `app.run()` を置きます。
4. `python ursina_game.py` のように実行します。READMEには、立方体を表示し、A/Dキーで動かす例が掲載されています。

## 変更履歴

- 2026-12-16: 初回登録
