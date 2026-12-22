---
name: "mago-3d-tiler"
genre: "other"
url: "https://github.com/Gaia3D/mago-3d-tiler"
repo: "Gaia3D/mago-3d-tiler"
license: "MPL-2.0"
stars: 389
language: "Java"
created: "2023-11-30"
updated: "2026-12-16"
forks: 56
open_issues: 41
commits_30d: 78
commit_cadence: "daily"
commits_90d: 100
size_kb: 548659
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122223146879099125"]
fetched_at: "2026-12-21T16:56:57.414253+00:00"
---

# mago-3d-tiler

## 出来ること

- READMEでは、3D Tiles生成ツールとして、3DS、OBJ、FBX、Collada DAE、glTF/GLB、CityGML、IFCなどの3D形式と、LAS/LAZ点群を扱うと説明されています。SHP、GeoJSON、GeoPackageの2D地理データから押し出しモデルを生成する機能、Proj4ライブラリを用いた座標変換、Dracoによるジオメトリ圧縮、KTX2によるテクスチャ圧縮、unlitマテリアル出力も記載されています。これらはREADMEにある機能説明であり、変換品質や性能の独立評価ではありません。

## 目的・背景

- READMEは、空間データをOGC 3D Tilesに変換し、デジタルツインサービスの基盤として利用するツールと説明しています。

## 依存関係

- READMEのJAR実行にはJDK 25が必要です。ソースからビルドする手順ではGitとGradleを使用します。Dockerイメージを使う場合はJavaなどを別途インストールせず実行できるとREADMEに記載されています。

## 実行条件

- README記載のDocker例は、ホストの`/workspace`をコンテナの`/workspace`へマウントし、`-input`と`-output`を指定します。例では入力ディレクトリ`/workspace/3ds-samples`、出力ディレクトリ`/workspace/sample-3d-tiles`、CRS `5186`を指定しています。JAR例は`java -jar mago-3d-tiler-x.x.x.jar -input <入力ディレクトリ> -output <出力ディレクトリ>`です。READMEの例ではJAR実行にJDK 25が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを使う場合、READMEの例に従い`docker pull gaia3d/mago-3d-tiler`を実行し、`docker run --rm -v "/workspace:/workspace" gaia3d/mago-3d-tiler -input /workspace/3ds-samples -output /workspace/sample-3d-tiles -crs 5186`で入力・出力ディレクトリを指定します。実際のデータや環境での動作は確認していません。

## 変更履歴

- 2026-12-22: 初回登録
