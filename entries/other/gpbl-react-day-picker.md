---
name: "React DayPicker"
genre: "other"
url: "https://github.com/gpbl/react-day-picker"
flags: ["unverified"]
risk_notes: "投稿ではAIコーディングエージェント向けに紹介されているが、READMEが説明する対象はReactコンポーネント。専用のエージェント連携機能はREADMEに記載されていない。"
repo: "gpbl/react-day-picker"
stars: 6941
forks: 803
open_issues: 34
size_kb: 126238
language: "TypeScript"
created: "2014-12-28"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 18
commits_90d: 22
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136304677390102710"]
fetched_at: "2026-12-25T04:46:18.204234+00:00"
---

# React DayPicker

## 出来ること

- 単日・複数日・期間の選択、独自の選択処理、入力欄との連携が可能。READMEではCSSによる装飾、描画要素の差し替え、ローカライズ、タイムゾーン対応も説明している。追加パッケージで複数の暦法に対応する。

## 目的・背景

- Webアプリの日付入力や期間選択を実装する際に、既存のReactコンポーネントを利用する。

## 依存関係

- React 16.8以降に対応。日付操作と書式設定にはdate-fnsを使用する。暦法の追加対応には対応する@daypicker/*パッケージを使用する。

## 実行条件

- React環境が必要。v10以降の推奨パッケージ名は@daypicker/react。TypeScriptで実装され、CommonJSとESMにコンパイルされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install @daypicker/react を実行。Reactコードで @daypicker/react から DayPicker、@daypicker/react/style.css からCSSを読み込む。mode="single"、selected、onSelect を指定する。期間選択の設定はREADMEからリンクされた選択モードの文書を参照する。

## 変更履歴

- 2026-12-25: 初回登録
