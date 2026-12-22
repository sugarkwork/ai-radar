---
name: "perfect-freehand"
genre: "other"
url: "https://github.com/steveruizok/perfect-freehand"
repo: "steveruizok/perfect-freehand"
license: "MIT"
stars: 5906
language: "HTML"
created: "2021-02-19"
updated: "2026-04-13"
forks: 222
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2366
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:44:31.206041+00:00"
---

# perfect-freehand

## 出来ること

- 入力点の配列から、ストロークを囲む輪郭点を生成するTypeScriptライブラリ。筆圧は入力点に指定でき、既定では点間距離に基づいてシミュレートされます。生成した点は任意の技術で描画でき、READMEにはSVGとHTML Canvasの描画例への案内があります。

## 目的・背景

- ユーザーのマウス移動などから得た点列を、輪郭を持つフリーハンドストロークに変換する用途です。READMEは、処理が入力点をスプライン点に整えた後、輪郭点を生成すると説明しています。

## 依存関係

- READMEに記載された導入方法は npm または yarn によるパッケージ追加です。その他の依存関係はREADMEの提示内容から確認できません。

## 実行条件

- READMEはTypeScript製と説明しています。利用例はJavaScriptのES module importを示し、npmまたはyarnで導入します。具体的なNode.jsやブラウザーのバージョン要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install perfect-freehand` または `yarn add perfect-freehand` で導入します。
2. `getStroke` を読み込み、`[[0, 0], [10, 5], [20, 8]]` のような入力点列を渡します。
3. 戻り値の輪郭点をSVG、HTML Canvasなど任意の方法で描画します。見た目は第2引数のオプションで調整できます。実機での動作は未確認です。

## 変更履歴

- 2026-12-22: 初回登録
