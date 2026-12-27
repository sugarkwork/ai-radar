---
name: "Chrono"
genre: "other"
url: "https://github.com/wanasit/chrono"
repo: "wanasit/chrono"
license: "MIT"
stars: 5311
language: "TypeScript"
created: "2012-08-04"
updated: "2026-12-27"
forks: 437
open_issues: 147
commits_30d: 28
commit_cadence: "daily"
commits_90d: 80
size_kb: 12239
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137120826403213736"]
fetched_at: "2026-12-27T18:53:54.869475+00:00"
---

# Chrono

## 出来ること

- テキストから日付・時刻表現を解析し、検出した範囲や解析結果を取得できる。基準日時・タイムゾーン、未来方向への解釈、タイムゾーン略称の対応を指定できる。予定の登録やカレンダー連携についてはREADMEに記載がない。

## 目的・背景

- さまざまな形式の日付・時刻をテキストから抽出するためのJavaScriptライブラリ。

## 依存関係

- READMEには依存ライブラリの一覧や追加の依存条件は記載されていない。npmでの導入例は `npm install --save chrono-node`。

## 実行条件

- JavaScript向け。READMEにNode.jsでのCommonJSおよびECMAScript import例がある。Node.jsのIntlモジュールを無効にした環境では、全ロケールを読み込むと特殊文字処理で問題が起こり得るため、必要なロケールだけをimportする方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語ロケール `ja` に対応するとREADMEに記載。利用時は `chrono.ja` を指定する例がある。既定設定はinternational Englishのみ。（出典: https://github.com/wanasit/chrono）

## 最短手順

- npmで `chrono-node` を導入し、`import * as chrono from 'chrono-node'` として読み込む。`chrono.parseDate('An appointment on Sep 12-13')` のように文字列を渡して解析する。

## 変更履歴

- 2026-12-27: 初回登録
