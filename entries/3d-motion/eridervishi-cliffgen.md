---
name: "cliffgen"
genre: "3d-motion"
url: "https://github.com/eridervishi/cliffgen"
repo: "eridervishi/cliffgen"
license: "MIT"
stars: 20
language: "Rust"
created: "2026-12-25"
updated: "2026-12-28"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 30802
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137639728438554647"]
fetched_at: "2026-12-28T22:25:52.682738+00:00"
---

# cliffgen

## 出来ること

- seed付きのシーンから侵食地形、崖、河川を生成し、ブラウザーでプレビューできる。16-bit heightmapや、土地・水・岩をまとめたGLBを書き出せる。Blenderを使い、付属の`tools/slate.py`から崖モデルを生成する方法も記載されている。生成モデルはUVとテクスチャなしの`.glb`で、頂点カラーに明暗や水の流れの情報を持つ。

## 目的・背景

- 作者は、ゲーム向けに作った侵食・崖生成コードを取り出したものと説明している。

## 依存関係

- 地形生成プログラムの実行にはRustが必要。水生成スクリプトにはPython、numpy、scipyが必要。崖モデルだけを作る場合はBlenderのみでよいとREADMEに記載。

## 実行条件

- 地形生成は`cargo run --release -- --view`で実行し、既定シーンを`out/`へ生成してブラウザー表示する。`--view`なしでは静止画を出力する。崖モデルは`blender -b --factory-startup --python tools/slate.py`で生成できる。READMEによれば、1 km²を0.5 m/pxで生成する処理は最近のノートPCで約10秒。ブラウザー表示には実GPU搭載PCが望ましく、スマートフォンでは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustを用意して`cargo run --release -- --view`を実行する。別seedは`cargo run --release -- --seed 7 --view`、独自シーンは`cargo run --release -- scenes/valley.json --view`で指定できる。崖モデルのみ作る場合はBlenderで`blender -b --factory-startup --python tools/slate.py`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
