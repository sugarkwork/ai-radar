---
name: "TileForge"
genre: "other"
url: "https://github.com/Oncillaa/tileforge"
repo: "Oncillaa/tileforge"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1008
archived: false
flags: ["unverified"]
risk_notes: "ゲームエンジン向けインポーターは含まれず、Unity/Godot/Tiledでの動作は未テストとREADMEに記載されています。物理的なAndroid/iOS端末も未テストです。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2137881346924007880"]
fetched_at: "2026-12-31T19:49:31.582281+00:00"
---

# TileForge

## 出来ること

- ブラウザー上で2Dタイルマップを作成・編集します。TerrainとDetailsの2レイヤーでブラシ、消しゴム、4近傍塗りつぶし、レイヤー別サンプルを利用できます。編集可能なTileForge JSON v1、表示中のレイヤーを合成した透過PNG、タイルセットのアトラスPNGを出力できます。マップは各軸4〜64タイル、内蔵タイルは20種類です。

## 目的・背景

- READMEでは、ゲームレベルのスケッチ、小さな環境、タイルマップのプロトタイプを作り、編集可能なマップまたはゲームサイズのPNGとして保持する用途を説明しています。

## 依存関係

- ブラウザーアプリにパッケージ依存関係はありません。ローカルサーバーとテストにはNode.js 20以上が必要です。

## 実行条件

- `npm start`でローカルサーバーを起動し、表示されたURLを開きます。単一HTML版は`npm run portable`で生成し、Chromiumまたは他のモダンなデスクトップブラウザーで`dist/tileforge.html`を開けます。READMEでは単一HTML版にパッケージインストール不要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 内蔵のBreakwater例を開くか空のマップを作成します。
2. TerrainまたはDetailsレイヤーを選び、タイルを選択してBrushで描画します。Eraser、Fill、Sampleも利用できます。
3. 作業を続ける場合はJSONを出力して後で開き直します。PNGは編集可能なプロジェクトではありません。
4. 全タイルを含むアトラスが必要ならatlas PNGをダウンロードします。

## 変更履歴

- 2026-12-31: 初回登録
