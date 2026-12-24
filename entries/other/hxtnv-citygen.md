---
name: "citygen"
genre: "other"
url: "https://github.com/hxtnv/citygen"
repo: "hxtnv/citygen"
license: "MIT"
stars: 30
language: "TypeScript"
created: "2026-11-25"
updated: "2026-11-29"
forks: 3
open_issues: 1
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 1975
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133736506338455923"]
fetched_at: "2026-12-24T13:54:55.842614+00:00"
---

# citygen

## 出来ること

- シード値と設定から、街路網、交差点、区画、歩道、車線・横断歩道などの道路標示、建物、木を含む街のレイアウトを生成する。既定の建物はプロシージャルなボックスで、独自モデルへの置き換えにも対応するとREADMEに記載。コアは道路中心線や区画、建物位置などのデータを返し、three.js以外の描画やUnity・Blenderへの出力にも利用できると説明されている。

## 目的・背景

- シードと設定を再利用して同じ街を生成できる、three.js向けの街生成ライブラリ。道路形状や区画、建物配置をまとめて生成し、必要に応じて独自の描画処理やモデルを組み合わせる用途を想定している。

## 依存関係

- `three` は任意のpeer dependency。メッシュ生成機能を使う場合に必要で、`citygen/core` のデータ生成には不要とREADMEに記載。

## 実行条件

- READMEは `three.js >= 0.160` を掲示している。npmで `citygen` と `three` をインストールする例があり、デモのローカル実行例はBunまたはnpmを案内。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install citygen three` の後、TypeScriptから `generateCity({ seed: 7, character: "city", width: 560, depth: 460 })` でデータを生成し、three.js利用時は `buildCityMeshes(city)` をシーンに追加する。three.jsを使わない場合は `citygen/core` から `generateCity` を読み込む。

## 変更履歴

- 2026-12-24: 初回登録
