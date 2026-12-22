---
name: "trimesh"
genre: "3d-motion"
url: "https://github.com/mikedh/trimesh"
flags: ["unverified"]
risk_notes: "投稿にある都市インフラ全体の検証機能はREADMEでは確認できない。レイメッシュ照会の記載はあるが、物理シミュレーション全般の提供は確認できない。信頼できないメッシュの読み込みには隔離環境が推奨される。"
repo: "mikedh/trimesh"
stars: 3782
forks: 769
open_issues: 425
size_kb: 34208
language: "Python"
created: "2013-07-29"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135231033612140760"]
fetched_at: "2026-12-22T13:20:41.422314+00:00"
---

# trimesh

## 出来ること

- READMEによると、STL、OBJ、PLY、GLTF/GLBなどの読み込み、メッシュの変換、閉じた表面の検査、体積計算、レイとメッシュの交差照会が可能。

## 目的・背景

- 三角形メッシュの操作と解析を行うPythonライブラリ。水中都市などの3D構造物では、個々のメッシュの幾何学的な検査に利用できる。

## 依存関係

- 必須依存はNumPy。凸包にはSciPy、グラフ操作にはNetworkX、高速レイ照会にはembreexを追加できる。

## 実行条件

- Python 3.10以上。公式READMEは配備時にバージョン固定を推奨。未信頼ファイルはリソース制限付きの読み取り専用コンテナなどで扱うことを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install trimesh` で基本構成を導入する。
2. `import trimesh` を実行する。
3. `mesh = trimesh.load_mesh('model.glb')` で手元のメッシュを読み込む。
4. `mesh.is_watertight` で閉じた表面か確認し、`mesh.bounding_box.extents` で軸平行境界箱の寸法を取得する。
複数インスタンスの情報を保持する場合は `trimesh.load_scene` を使う。

## 変更履歴

- 2026-12-22: 初回登録
