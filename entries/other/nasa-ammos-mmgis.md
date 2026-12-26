---
name: "MMGIS (Multi-Mission Geographic Information System)"
genre: "other"
url: "https://github.com/NASA-AMMOS/MMGIS"
repo: "NASA-AMMOS/MMGIS"
license: "Apache-2.0"
stars: 246
language: "JavaScript"
created: "2019-03-28"
updated: "2026-12-26"
forks: 93
open_issues: 139
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 212690
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124027529845723537"]
fetched_at: "2026-12-26T09:42:37.688744+00:00"
---

# MMGIS (Multi-Mission Geographic Information System)

## 出来ること

- 地球・月・惑星の地理データをWeb上で扱うGIS。Leafletベースの2DマップとCesium/Lithosphereによる3D地球儀を同期して表示でき、惑星投影やカスタム座標系にも対応するとREADMEに記載されています。距離測定、標高プロファイル、見通し解析、複数ユーザーのリアルタイム共同描画、複数ミッションのホストに対応。GeoJSON、Shapefile、GeoTIFF、COG、OBJ、GLTFなどのデータ形式が挙げられています。

## 目的・背景

- 地球・月・惑星の可視化、研究、科学、計画、運用向けのWebベース地図システムとして説明されています。ミッションごとのマップを設定するグラフィカルなインターフェースを備え、データは利用者が所有し、データ処理は利用者の責任とREADMEに記載されています。

## 依存関係

- READMEのバッジにはNode.js 22以上、PostgreSQL 16以上とあります。サンプルのDocker Compose構成はアプリケーションとPostGISを導入したPostgreSQLデータベースを定義しています。STACおよびTiTilerサービスは任意と説明されています。

## 実行条件

- READMEはDockerでのセットアップを推奨しています。事前ビルド済みDockerイメージを指定するか、リポジトリをcloneして `docker build -t <image tag> .` でローカルビルドできます。`sample.env`を`.env`にコピーしてDB_NAME、DB_USER、DB_PASSなどを設定し、サンプルComposeファイルを`docker-compose.yml`として用意した後、`docker-compose up -d`で起動する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `docker-compose.sample.yml`を`docker-compose.yml`にコピーする。
2. `.env`を用意し、DB_NAME、DB_USER、DB_PASSを設定する。Compose内のPostGIS/PostgreSQLを使う場合はDB_HOSTにサービス名を指定する。
3. Compose内の`POSTGRES_PASSWORD`を設定し、MMGISの`DB_PASS`と合わせる。
4. `docker-compose up -d`で起動する。

READMEは初回の管理者アカウント作成と一回限りのセットアップコードについても案内しています。

## 変更履歴

- 2026-12-26: 初回登録
