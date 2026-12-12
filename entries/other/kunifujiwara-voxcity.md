---
name: "VoxCity"
genre: "other"
url: "https://github.com/kunifujiwara/VoxCity"
repo: "kunifujiwara/VoxCity"
license: "MIT"
stars: 644
language: "Python"
created: "2024-08-24"
updated: "2026-11-26"
forks: 77
open_issues: 2
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 83
size_kb: 176276
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・データソース説明はプロジェクトの記載に基づき、独立した実機検証ではない。READMEの提供内容はQuick StartのpipインストールとPython例の途中までで、依存関係・実行条件・ライセンス等に関するREADME本文の照合はこの入力範囲では未完了。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/dextune/status/2121408019573674199"]
fetched_at: "2026-12-12T23:21:02.618837+00:00"
---

# VoxCity

## 出来ること

- 公式READMEは、オープンな地理空間データから建物・樹木・土地被覆・地形を統合した3Dボクセル都市モデルを生成すると説明している。日射、天空・緑視率、ランドマーク可視性などの解析と、ENVI-met、PALM、OBJ等への出力を案内している。これらはREADME記載の機能説明であり、個別環境での動作確認を示すものではない。

## 目的・背景

- 都市環境のシミュレーションに利用できる3D都市モデルを、オープンな地理空間データから作成するプロジェクト。READMEは、データソースの自動選択、統合ボクセルモデル、環境解析を主な用途として挙げている。

## 依存関係

- READMEのインストール手順では、Python 3.10–3.13、GDAL、timezonefinderを挙げ、GDALとtimezonefinderはconda-forgeから、VoxCity本体はpipから導入する。GPU加速は任意のvoxcity[gpu]導入でTaichiを追加する。Earth Engineの利用も任意で、Cloud Project設定と認証が必要と記載されている。

## 実行条件

- ローカルではPython 3.10–3.13を用意し、conda環境にGDALとtimezonefinderを導入してからpip install voxcityを実行する。READMEは、Earth Engineなしでも利用でき、Earth Engine有効化時には追加データソースが選択対象になると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startは、pip install voxcityの後、Pythonでfrom voxcity.generator import get_voxcityを読み込み、対象地域の経度・緯度の矩形頂点を指定し、get_voxcity(rectangle_vertices, meshsize=5)を呼び出す例を示す。例はシアトルの約450m四方を対象としている。

## 変更履歴

- 2026-12-12: 初回登録
