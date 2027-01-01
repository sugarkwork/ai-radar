---
name: "World Atlas TopoJSON"
genre: "link-asset"
url: "https://github.com/topojson/world-atlas"
repo: "topojson/world-atlas"
license: "ISC"
stars: 1242
language: "Shell"
created: "2013-02-14"
updated: "2021-08-11"
forks: 156
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 609
archived: true
flags: ["unverified"]
risk_notes: "READMEはNatural Earth由来のデータとファイル内容を説明していますが、このリポジトリでの素材利用条件や再配布条件は添付READMEに記載がありません。確認できる利用条件は不明です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138253770391703894"]
fetched_at: "2027-01-01T00:19:20.417214+00:00"
---

# World Atlas TopoJSON

## 出来ること

- Natural Earth version 4.1.0由来の地理ベクターデータをTopoJSON形式で提供。国境と陸地のデータがあり、110m・50m・10mの縮尺別ファイルを収録しています。README記載のファイルは量子化済みで、投影前の球面座標（十進度）です。

## 目的・背景

- Natural EarthのベクターデータをTopoJSONとして再配布するリポジトリです。

## 依存関係

- READMEの利用例ではブラウザー描画にd3-geoとCanvasまたはSVG、Node.js描画にd3-geoとnode-canvasを使用しています。

## 実行条件

- READMEにブラウザーおよびNode.jsでの利用例があります。Node.jsのバージョンや各依存パッケージのバージョン要件は添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: world-atlas の配布コード（リポジトリ内 LICENSE の対象）: ISC license。付属する Natural Earth 由来の地理データは別扱いで、Natural Earth はそのサイトの地図データを public domain と明記しています。（出典: https://github.com/topojson/world-atlas/blob/master/LICENSE）
商用利用: world-atlas のコード: 商用を含む任意目的で使用・複製・改変・配布可。ただし著作権表示と許諾文をすべてのコピーに含める条件があります。Natural Earth 由来データ: Natural Earth は個人・教育・商用利用を認め、地図データの変更や電子配布等も可としています。これは第三者由来データ全般への許諾を示すものではありません。（出典: https://github.com/topojson/world-atlas/blob/master/LICENSE）
クレジット表記: world-atlas のコード: 著作権表示と許諾文をすべてのコピーに含める必要があります（LICENSE 記載）。Natural Earth データ: クレジットは不要。任意で記載する場合の短い表記は “Made with Natural Earth.” です。許諾文同梱とクレジット掲載は別の条件です。（出典: https://www.naturalearthdata.com/about/terms-of-use/）
対応ファイル形式: world-atlas のREADMEが列挙するデータ形式は TopoJSON の .json ファイル。具体的な配布ファイル: countries-110m.json、countries-50m.json、countries-10m.json、land-110m.json、land-50m.json、land-10m.json。README は Natural Earth vector data version 4.1.0 を TopoJSON として再配布すると説明しています。（出典: https://github.com/topojson/world-atlas）

## 最短手順

- READMEのFile Referenceにある縮尺別TopoJSONファイルを利用し、掲載されたd3-geoのCanvas、SVG、またはNode.jsとnode-canvasの例を参照してください。

## 変更履歴

- 2027-01-01: 初回登録
