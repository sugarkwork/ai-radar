---
name: "ArcticDB"
genre: "finance-quant"
url: "https://github.com/man-group/ArcticDB"
repo: "man-group/ArcticDB"
license: "unknown"
stars: 2668
language: "C++"
created: "2022-11-11"
updated: "2026-11-28"
forks: 240
open_issues: 370
commits_30d: 61
commit_cadence: "daily"
commits_90d: 100
size_kb: 278994
archived: false
flags: ["unverified"]
risk_notes: "READMEは本番利用またはDatabase Serviceに有料ライセンスが必要と説明している。GitHub APIのlicense値はunknownだが、READMEにはBusiness Source License 1.1と記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/51bodila/status/2126442784148337083"]
fetched_at: "2026-11-29T01:33:35.793749+00:00"
---

# ArcticDB

## 出来ること

- PythonからPandas DataFrame、NumPy配列、ネイティブ型をS3またはLMDBへ読み書きできるDataFrameデータベース。時系列データの検索、データの過去バージョン参照、スキーマに縛られない追記・更新、データのフィルタリングや集計をREADMEで説明している。これらは配布者の説明であり、独立した性能測定は示されていない。

## 目的・背景

- Pythonデータサイエンス向けのサーバーレスDataFrameデータベースとして説明されており、Arcticの後継として2023年3月に公開されたとREADMEに記載されている。

## 依存関係

- READMEの例ではPythonから利用し、PandasとNumPyでDataFrameを作成する。保存先としてS3またはローカルディスク上のLMDBを選べる。

## 実行条件

- READMEの現行版バイナリ対応表では、PyPIはPython 3.9〜3.14、conda-forgeはPython 3.10〜3.14に対応。OS・CPU別の配布状況に差がある。READMEは本番利用（業務・商用を含む）またはDatabase Serviceに有料ライセンスが必要と記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install arcticdb` または `conda install -c conda-forge arcticdb` で導入し、`import arcticdb as adb`。ローカルディスクなら `adb.Arctic("lmdb:///<path>")`、S3なら例にある接続URIでインスタンスを作成する。`create_library`でライブラリを作成し、`lib.write("my_data", df)`で保存、`lib.read("my_data")`で読み戻す。

## 変更履歴

- 2026-12-04: 初回登録
