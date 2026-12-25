---
name: "Puck"
genre: "other"
url: "https://github.com/puckeditor/puck"
repo: "puckeditor/puck"
stars: 13902
forks: 1088
open_issues: 192
size_kb: 9864
language: "TypeScript"
created: "2023-06-02"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 39
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2133564811107528738"]
fetched_at: "2026-12-25T06:25:56.642313+00:00"
---

# Puck

## 出来ること

- Reactの独自コンポーネントを使ったドラッグ＆ドロップ式の編集画面を構築できる。既存アプリにReactコンポーネントとして組み込み、編集データをバックエンドに保存する処理を接続できる。

## 目的・背景

- 作者は、コンポーネントとデータを利用者側で所有できるオープンソースの編集基盤として説明している。任意のバックエンドとしてPuck Cloudも紹介されている。

## 依存関係

- Reactアプリと @puckeditor/core を使用する。READMEの基本手順では既存バックエンドに接続でき、Puck Cloudは任意。

## 実行条件

- Reactの実行環境とnpmを使用する。READMEにはNode.jsやReactの最低バージョン、OS別条件の明記がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm i @puckeditor/core --save を実行する。
2. config.components にコンポーネントの fields と render を定義する。
3. Puck に config、data、onPublish を渡して編集画面を表示する。
4. onPublish の保存処理をバックエンドに接続する。
5. 共通の config と保存済み data を Render に渡してページを表示する。READMEの save 関数は空の例で、保存処理の実装が必要。

## 変更履歴

- 2026-12-25: 初回登録
