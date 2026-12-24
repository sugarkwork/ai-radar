---
name: "Tippecanoe"
genre: "other"
url: "https://github.com/felt/tippecanoe"
repo: "felt/tippecanoe"
license: "BSD-2-Clause"
stars: 1647
language: "C++"
created: "2022-08-15"
updated: "2026-12-09"
forks: 149
open_issues: 179
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 117948
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135753797452595323"]
fetched_at: "2026-12-24T05:16:23.183296+00:00"
---

# Tippecanoe

## 出来ること

- 大規模または小規模なGeoJSON、FlatGeobuf、CSVの地物データからベクトルタイルセットを作成する。入力ファイルごとに独立したレイヤーを作成でき、ファイルを指定しない場合は標準入力からGeoJSONを読み込む。

## 目的・背景

- READMEでは、ズームレベルに応じてデータの密度や分布を見られるスケール非依存の表示を目的として説明している。機能説明はプロジェクトREADMEに基づき、独立した性能評価は確認していない。

## 依存関係

- READMEに記載されたUbuntuでのソースビルド手順は、C++コンパイラおよび前提パッケージが必要。前提パッケージの詳細はREADMEの該当記述だけでは特定できない。

## 実行条件

- READMEにはmacOSでHomebrewを使う導入例、Ubuntuでソースを取得してmakeする導入例がある。利用例はtippecanoeコマンドでMBTiles出力を作成する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `tippecanoe -zg -o out.mbtiles --drop-densest-as-needed in.geojson`。`-zg`で最大ズームを自動選択し、タイルが大きすぎる場合は`--drop-densest-as-needed`で低ズームの目立ちにくい地物を間引く。これはREADME記載の手順・説明であり、実環境での動作確認ではない。

## 変更履歴

- 2026-12-24: 初回登録
