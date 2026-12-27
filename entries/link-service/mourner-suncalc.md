---
name: "SunCalc"
genre: "link-service"
url: "https://github.com/mourner/suncalc"
repo: "mourner/suncalc"
license: "BSD-2-Clause"
stars: 3531
language: "JavaScript"
created: "2011-08-25"
updated: "2026-11-10"
forks: 448
open_issues: 14
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 384
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137120826403213736"]
fetched_at: "2026-12-27T18:53:38.055064+00:00"
---

# SunCalc

## 出来ること

- 太陽の位置、日の出・日の入りや薄明などの日照時刻、月の位置・月の出入り・月相を計算する。READMEでは、任意の日時と場所に対する計算ライブラリとして説明されている。

## 目的・背景

- アプリで使う日の出・日の入り等の計算を、JavaScriptライブラリとして利用できる。投稿は日の出・日の入り時刻を計算する小機能の例として紹介している。

## 依存関係

- READMEでは依存関係なしと説明されている。

## 実行条件

- JavaScript。npm経由で導入するか、ブラウザーでjsDelivrから利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install suncalc`で導入し、`import * as SunCalc from 'suncalc'`で読み込む。`SunCalc.getTimes(new Date(), 51.5, -0.1)`のように日時・緯度・経度を渡すと日の出・日の入り等を取得できる。

## 変更履歴

- 2026-12-27: 初回登録
