---
name: "CountUp.js"
genre: "other"
url: "https://github.com/inorganik/countUp.js"
repo: "inorganik/countUp.js"
license: "MIT"
stars: 8137
forks: 1342
open_issues: 16
size_kb: 2731
language: "TypeScript"
created: "2013-12-30"
updated: "2026-10-17"
archived: false
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135324772015947954"]
fetched_at: "2026-12-22T17:30:05.046047+00:00"
---

# CountUp.js

## 出来ること

- 数値を指定値までカウントするアニメーションを表示できます。開始値・終了値に応じて増加と減少の両方に対応し、桁区切り、イージング、接頭辞・接尾辞、表示時の自動アニメーションなどを設定できます。READMEは全ブラウザー対応と説明しています。

## 目的・背景

- 数値の変化を視覚的にアニメーション表示するJavaScriptライブラリです。READMEでは軽量で依存関係がないクラスとして説明されています。

## 依存関係

- READMEでは依存関係なしとされています。npmパッケージ名は `countup.js` です。

## 実行条件

- ES moduleとして利用でき、UMD版も含まれます。module対応スクリプトをローカルで実行する場合は、ブラウザーのCORSエラーを避けるため簡易ローカルサーバーが必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i countup.js` でインストールします。
2. `import { CountUp } from 'countup.js';` で読み込みます。
3. 対象要素のIDと終了値を渡して `new CountUp('targetId', 5234)` を作成します。
4. `countUp.start()` を呼び出します。READMEの例では、開始前に `countUp.error` を確認しています。

## 変更履歴

- 2026-12-22: 初回登録
