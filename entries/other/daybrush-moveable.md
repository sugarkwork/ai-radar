---
name: "Moveable"
genre: "other"
url: "https://github.com/daybrush/moveable"
repo: "daybrush/moveable"
license: "MIT"
stars: 10759
language: "TypeScript"
created: "2019-07-05"
updated: "2024-06-03"
forks: 656
open_issues: 454
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 80957
archived: false
flags: ["unverified"]
risk_notes: "元投稿はオンライン画像編集UIを構成する10個の部品を紹介していますが、この候補について確認できたのはMoveableの機能と基本導入例です。投稿で述べられたドラッグ回転用途における具体的な組み込み方法や、オンライン編集画面での動作は個別に確認していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137504941988253702"]
fetched_at: "2026-12-28T17:13:58.647306+00:00"
---

# Moveable

## 出来ること

- DOMおよびSVG要素にドラッグ、リサイズ、スケール、回転、ワープ、ピンチ、グループ操作、ガイドラインへのスナップなどを付加するライブラリです。READMEは主要ブラウザー、SVG要素、3D Transformのサポートも記載しています。

## 目的・背景

- 元投稿者は、10個のオープンソース部品を組み合わせたオンライン画像編集UIの部品リストとしてMoveableを挙げ、「ドラッグ回転」と説明しています。これは投稿者の用途説明であり、当該編集UIでの実装や動作を独立確認したものではありません。

## 依存関係

- READMEに示された導入方法は `npm i moveable`、またはブラウザーで配布スクリプトを読み込む方法です。フレームワーク別パッケージとしてReact、Preact、Angular、Vue、Vue 3、Svelte、Litへのリンクも掲載されています。

## 実行条件

- READMEの利用例はTypeScript形式で、`moveable`からMoveableをimportし、対象要素と`draggable`、`resizable`、`scalable`、`rotatable`等の設定を指定します。READMEは主要ブラウザー対応を記載していますが、対応ブラウザーの版や詳細な実行環境は提示された資料では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i moveable`でインストールします。2. `moveable`からMoveableをimportし、コンテナと対象要素を指定してインスタンスを作成します。3. 必要な機能を有効化します。例：`new Moveable(document.body, { target: document.querySelector(".target"), container: document.body, draggable: true, rotatable: true })`。

## 変更履歴

- 2026-12-28: 初回登録
