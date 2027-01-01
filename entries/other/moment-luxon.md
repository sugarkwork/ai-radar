---
name: "Luxon"
genre: "other"
url: "https://github.com/moment/luxon"
repo: "moment/luxon"
language: "JavaScript"
archived: false
flags: ["unverified"]
risk_notes: "READMEには対応するJavaScript実行環境やバージョンの具体的な条件が記載されていません。投稿にある旅行映像の生成例や距離計算などでの利用は、READMEからは確認できません。"
stars: 16457
forks: 862
open_issues: 275
size_kb: 100637
created: "2015-11-30"
updated: "2026-08-09"
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138253770391703894"]
fetched_at: "2027-01-01T00:20:03.329556+00:00"
---

# Luxon

## 出来ること

- JavaScriptで日付と時刻を扱うライブラリ。READMEはDateTime、Duration、Interval、日時の解析・書式設定、ネイティブのタイムゾーンおよびIntl対応を挙げています。投稿は時差・夏時間・日付切替への利用を述べていますが、旅行映像の生成例はREADMEでは確認できません。

## 目的・背景

- 投稿では、訪問先に応じた時刻や夏時間の計算に使う候補として紹介されています。ライブラリの機能説明は公式READMEに基づきます。

## 依存関係

- READMEによると、ロケールファイルやタイムゾーンファイルは不要で、ネイティブのタイムゾーンおよびIntl対応を利用します。

## 実行条件

- JavaScriptライブラリです。具体的な実行環境や対応バージョンは、添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `DateTime.now().setZone("America/New_York").minus({ weeks: 1 }).endOf("day").toISO()`。現在時刻を指定タイムゾーンに設定し、期間を調整してISO形式へ変換する例です。

## 変更履歴

- 2027-01-01: 初回登録
