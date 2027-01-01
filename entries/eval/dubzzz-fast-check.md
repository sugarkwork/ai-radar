---
name: "fast-check"
genre: "eval"
url: "https://github.com/dubzzz/fast-check"
repo: "dubzzz/fast-check"
license: "MIT"
stars: 5522
language: "TypeScript"
created: "2017-10-30"
updated: "2026-12-31"
forks: 226
open_issues: 70
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 61074
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2138724231231758337"]
fetched_at: "2027-01-01T01:57:57.225916+00:00"
---

# fast-check

## 出来ること

- JavaScript/TypeScriptのコードについて、生成した入力を使い、定義した性質が成り立つかをテストする。READMEにはMochaで文字列関数の性質を検査する例があり、失敗時にはseed、入力、縮小回数などを含む出力例が示されている。

## 目的・背景

- Property-based testing framework。READMEは、値を生成して性質を確認する方法を紹介し、モデルベーステストや非同期処理の競合検出などの機能も説明している。これらはREADME上の説明であり、独立した効果測定は提示されていない。

## 依存関係

- READMEにある導入方法はpnpm、yarn、npmのいずれかでfast-checkを開発依存として追加するもの。追加の実行時依存関係や必要なNode.jsの版は、添付READMEでは確認できない。

## 実行条件

- JavaScript/TypeScript向け。READMEにはMochaの利用例のほか、ava、jasmine、jest、tapeとの統合例へのリンクがある。OSや必要なランタイムの版は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install fast-check --save-dev`（またはREADME記載のpnpm/yarnコマンド）で導入する。2. `import * as fc from 'fast-check'` で読み込む。3. `fc.assert(fc.property(fc.string(), ...))` の形で入力生成器と検査する性質を渡す。

## 変更履歴

- 2027-01-01: 初回登録
