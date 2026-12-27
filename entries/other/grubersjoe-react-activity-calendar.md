---
name: "React Activity Calendar"
genre: "other"
url: "https://github.com/grubersjoe/react-activity-calendar"
repo: "grubersjoe/react-activity-calendar"
license: "MIT"
stars: 603
language: "TypeScript"
created: "2021-06-14"
updated: "2026-12-21"
forks: 42
open_issues: 3
commits_30d: 22
commit_cadence: "daily"
commits_90d: 24
size_kb: 50846
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137120826403213736"]
fetched_at: "2026-12-27T18:53:43.843112+00:00"
---

# React Activity Calendar

## 出来ること

- 活動データを日付ごとのヒートマップ形式のカレンダーに表示するReactコンポーネント。活動レベル数の指定、カラーテーマ、ライト／ダーク表示、ツールチップ、イベントハンドラー、ローカライズに対応するとREADMEに記載されています。活動レベルの分類・データ生成は利用側で行います。

## 目的・背景

- アプリに活動履歴やチェックイン状況を格子状のカレンダーで表示する用途に使えます。READMEはReactフレームワークごとの動作例としてAstro、Next.js、Remix、Viteを挙げ、SSR対応を記載しています。Create React Appはサポート対象外と説明されています。

## 依存関係

- README記載の導入方法は `npm install react-activity-calendar` です。

## 実行条件

- Reactコンポーネントとして利用します。READMEには活動データの形として `date`、`count`、`level` を持つオブジェクトの配列が示され、既定のlevel範囲は0〜4です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install react-activity-calendar` を実行します。
2. `ActivityCalendar` をimportします。
3. `date`、`count`、`level` を含む活動データ配列を用意し、`<ActivityCalendar data={data} />` として表示します。

## 変更履歴

- 2026-12-27: 初回登録
