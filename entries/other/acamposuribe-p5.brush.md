---
name: "p5.brush.js"
genre: "other"
url: "https://github.com/acamposuribe/p5.brush"
repo: "acamposuribe/p5.brush"
license: "MIT"
stars: 1660
language: "JavaScript"
created: "2023-10-30"
updated: "2026-11-30"
forks: 136
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 74
size_kb: 38153
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137901069581660486"]
fetched_at: "2027-01-01T00:04:00.234258+00:00"
---

# p5.brush.js

## 出来ること

- p5.jsに自然な描線のブラシ、塗り、ハッチング、ベクターフィールドなどを追加する。カスタムブラシやベクターフィールド、クリッピング、バッファーにも対応するとREADMEに記載されている。

## 目的・背景

- ジェネラティブアートや高解像度印刷向けの描画ツールとして紹介されている。

## 依存関係

- p5 buildはp5.js 2.x以上とWEBGLキャンバスが必要。standalone buildはp5.js不要で、WebGL2対応ブラウザーが必要。

## 実行条件

- p5 buildでは `createCanvas(w, h, WEBGL)` でキャンバスを作成する。standalone buildでは `brush.createCanvas(w, h)` を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- p5.jsのWEBGLキャンバスを作成し、`brush.set(name, color, weight)` でブラシを選び、`brush.line()`、`brush.rect()`、`brush.circle()` などで描画する。NPM利用時は `npm install p5.brush --save`。

## 変更履歴

- 2027-01-01: 初回登録
