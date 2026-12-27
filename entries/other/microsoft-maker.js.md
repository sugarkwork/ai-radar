---
name: "Maker.js"
genre: "other"
url: "https://github.com/microsoft/maker.js"
repo: "microsoft/maker.js"
license: "Apache-2.0"
stars: 2088
language: "TypeScript"
created: "2015-05-08"
updated: "2026-12-20"
forks: 310
open_issues: 75
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 11
size_kb: 16103
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131431999181291634"]
fetched_at: "2026-12-27T15:43:21.549341+00:00"
---

# Maker.js

## 出来ること

- 線・円弧・円を使った2D図面の作成、モデルの合成・変形・測定、パスの交差判定、フィレット、ブーリアン演算、パスの拡張、モデルの行・列・グリッド等への配置に対応。READMEには2D形式としてDXF、SVG、PDF、3D形式としてJscad Script、Jscad CSG object、STLの出力が記載されています。

## 目的・背景

- READMEでは、当初はCNCやレーザーカッター向けに設計され、ほかの用途にもプログラムから図形を作成できるライブラリと説明されています。

## 依存関係

- READMEに記載された追加依存: フォント機能にはopentype.jsが必要。ブラウザーでBezier曲線を扱う場合はBezier.jsが必要で、フォント機能ではBezier.jsとopentype.jsの両方が必要とされています。

## 実行条件

- Node.jsとWebブラウザーの両方で動作するとREADMEに記載。Node.jsでは`npm install makerjs --save`で導入する手順が示されています。ブラウザーでは配布済みスクリプトを読み込む方法が示され、追加ライブラリが必要な場合があるとの注記があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは`npm install makerjs --save`を実行し、JavaScriptから`require('makerjs')`で参照します。ブラウザーではREADME記載のMaker.jsスクリプトをHTMLの`script`タグで読み込み、JavaScriptから参照します。

## 変更履歴

- 2026-12-27: 初回登録
