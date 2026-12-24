---
name: "Code Any Shape"
genre: "3d-motion"
url: "https://github.com/dyfcalid/code-any-shape"
repo: "dyfcalid/code-any-shape"
license: "Apache-2.0"
stars: 286
language: "Python"
created: "2026-12-07"
updated: "2026-12-24"
forks: 17
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 10659
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく情報で、実用性・再現性は独立検証していない。README記載の推奨実行環境はLinux、Python 3.11以上、NVIDIA GPU 16 GB。Blender 5.0.1を既定とし、別経路ではPython 3.13とBlender 5.2.6のbpyを利用する。Blender版によって生成メッシュにわずかな差があり得るとREADMEに記載。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2135793299965489210"]
fetched_at: "2026-12-24T07:46:13.843001+00:00"
---

# Code Any Shape

## 出来ること

- 1枚の物体画像から、編集可能なGeoFuncプログラムを生成します。READMEでは、4B vision-language modelが単一のforward passでプログラムを出力し、Blenderが形状を再構築すると説明しています。生成物は固定メッシュではなくコードで編集でき、定数を変更して再実行できます。機械部品、建築、日用品、乗り物、有機形状などを対象領域として掲げています。

## 目的・背景

- 形状生成をプログラムとして表現し、部品を関数、主要寸法を名前付き定数として編集できるようにする設計です。READMEによると、推論時のrender-and-compareループを学習時に移し、形状ごとに1回のforward passで生成します。これらはREADMEの説明であり、独立した性能検証ではありません。

## 依存関係

- リポジトリをeditable installするとGeoFuncもPyPIから導入されます。生成プログラムの実行にはBlender 5.0.1が既定です。代替として、Python 3.13環境で`geofunc[bpy]`を導入し、Blender 5.2.6の`bpy`ランタイムを使う方法が記載されています。多数画像のバッチ生成には任意で`.[vllm]`を導入できます。

## 実行条件

- README記載の基本条件はLinux、Python 3.11以上、16 GBメモリのNVIDIA GPUです。既定のGeoFuncランタイムにはBlender 5.0.1を別途用意し、`GEOFUNC_BLENDER`で実行ファイルを指定します。`bpy`経路はPython 3.13向けの`pip install "geofunc[bpy]"`と`GEOFUNC_RUNTIME=bpy`を使用します。READMEは、Blenderのバージョンが異なると生成メッシュにごく小さな差が出る可能性を記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順例：`git clone https://github.com/dyfcalid/code-any-shape.git`、`cd code-any-shape`、`pip install -e .`。Blender 5.0.1を用意して`export GEOFUNC_BLENDER=/path/to/blender-5.0.1-linux-x64/blender`を設定し、`geofunc doctor`でランタイム等を確認します。画像から生成するには`cas generate examples/images/skateboard.png`。生成された`.py`の定数を変更し、`cas run outputs/skateboard.py`で再構築する例が載っています。

## 変更履歴

- 2026-12-24: 初回登録
