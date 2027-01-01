---
name: "overturemaps-py"
genre: "other"
url: "https://github.com/OvertureMaps/overturemaps-py"
repo: "OvertureMaps/overturemaps-py"
license: "MIT"
stars: 307
language: "Python"
created: "2024-04-05"
updated: "2026-12-30"
forks: 53
open_issues: 5
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 63
size_kb: 1684
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139038650541211683"]
fetched_at: "2027-01-01T19:23:18.709013+00:00"
---

# overturemaps-py

## 出来ること

- Overtureデータを地域指定でダウンロードし、GeoParquetなどの形式に変換できる。READMEには `download`、GERS IDによる単一feature検索の `gers`、リリース確認の `releases`、リリース間の変更照会 `changelog` が記載されている。

## 目的・背景

- Overture Maps Foundation公式のPythonコマンドラインツール。複数のソースから得た地理データを共通スキーマに正規化して提供するOvertureデータへのアクセスを支援する。

## 依存関係

- READMEにはpip、Homebrew、conda-forge、uvxによる導入方法が記載されている。追加の依存関係はREADMEに記載なし。

## 実行条件

- READMEはLinux、macOS、Windows向けのスタンドアロンバイナリを案内している。Pythonの必要バージョンなどの詳細条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pipで導入する場合は `pip install overturemaps`。例として、`overturemaps download --bbox=-71.068,42.353,-71.058,42.363 -f geoparquet --type=building -o boston.parquet` で指定範囲のbuildingデータをGeoParquetとして保存する手順がREADMEにある。

## 変更履歴

- 2027-01-01: 初回登録
