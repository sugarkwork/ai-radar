---
name: "City Map Poster Generator"
genre: "link-asset"
url: "https://github.com/originalankur/maptoposter"
repo: "originalankur/maptoposter"
license: "MIT"
stars: 14390
language: "Python"
created: "2026-01-08"
updated: "2026-08-06"
forks: 1255
open_issues: 63
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 319952
archived: false
flags: ["unverified"]
risk_notes: "READMEの提示部分では、外部データ取得元や追加の利用条件は確認できない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/bkdgiffug/status/2121678551388913951"]
fetched_at: "2026-12-16T02:44:55.529308+00:00"
---

# City Map Poster Generator

## 出来ること

- READMEでは、都市の地図をテーマ別のミニマルなポスターとして生成できると説明されている。テーマは17種類と記載され、幅・高さ、地図の中心座標、表示する都市名・国名、フォントを指定できる。掲載されている作例には東京の日本語表示がある。これらは作者の説明と例であり、生成結果の品質や各地での再現性は独立確認していない。

## 目的・背景

- 都市の地図を印刷や壁紙などに使えるポスター画像にするプロジェクト。READMEには300 DPIを前提にした画像サイズ例と、距離設定の目安が掲載されている。

## 依存関係

- README記載の導入方法はuv、またはPythonのvenvとrequirements.txt。uvでは初回実行時に依存関係を自動インストールすると説明されている。フォントはGoogle Fontsから自動取得され、fonts/cache/に保存されるとの記載がある。

## 実行条件

- READMEはuvまたはPythonの仮想環境での実行例を示している。pip + venvの手順にはWindows用の仮想環境有効化コマンドもある。OS別の対応範囲や、外部地図・ジオコーディングサービスの条件は提示されたREADME部分から確認できない。

対応言語: READMEのi18n例では日本語、韓国語、タイ語、アラビア語、中国語（簡体字）、クメール語の都市名・国名を表示名として指定する例がある。これは表示文字列の例で、入力言語対応全般を示すものではない。（出典: https://github.com/originalankur/maptoposter）
日本語対応: 日本語の都市名・国名をdisplay-city/display-countryで指定し、Noto Sans JPを選ぶ例がREADMEにある。表示文字列の例として確認できる。（出典: https://github.com/originalankur/maptoposter）

## 最短手順

- README記載のuv手順：uvを用意し、`uv run ./create_map_poster.py --city "Paris" --country "France"` を実行する。pip + venvを使う場合は、READMEのInstallationにある仮想環境作成・有効化と `pip install -r requirements.txt` の後、`python create_map_poster.py --city "Paris" --country "France"` を実行する。テーマは `-t`、距離は `-d` で指定できる。

## 変更履歴

- 2026-12-16: 初回登録
