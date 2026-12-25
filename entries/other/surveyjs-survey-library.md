---
name: "SurveyJS Form Library"
genre: "other"
url: "https://github.com/surveyjs/survey-library"
repo: "surveyjs/survey-library"
stars: 4953
forks: 950
open_issues: 428
size_kb: 403450
language: "TypeScript"
created: "2015-08-14"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136184636015321257"]
fetched_at: "2026-12-25T05:25:42.545239+00:00"
---

# SurveyJS Form Library

## 出来ること

- JSON定義から動的フォーム、複数ページのフォーム、アンケート、クイズを描画する。条件分岐、入力検証、計算、回答収集、テーマ変更に対応。回答はアプリ側のバックエンドに送信できる。

## 目的・背景

- React、Angular、Vue 3、素のJavaScriptアプリにフォームを組み込むためのMITライセンスのライブラリ。READMEによるとブラウザーで動作し、SurveyJSのバックエンドは必須ではない。

## 依存関係

- フレームワーク別の描画パッケージを導入すると、フォームモデルや条件分岐、検証を担うsurvey-coreも導入される。

## 実行条件

- ブラウザーでフォームを描画するWebアプリが対象。利用するフレームワークに対応するnpmパッケージを選ぶ。回答の永続化にはアプリ側で保存先を用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Reactなら `npm install survey-react-ui` を実行する。Angularは `survey-angular-ui`、Vue 3は `survey-vue3-ui`、素のJavaScriptは `survey-js-ui` を選ぶ。
2. SurveyJS形式のJSONで質問とフォーム構造を定義する。
3. 対応する描画パッケージでフォームを表示する。
4. 送信された回答をアプリのバックエンドへ渡し、任意の保存先に記録する。

## 変更履歴

- 2026-12-25: 初回登録
