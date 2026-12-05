---
name: "Material Web"
genre: "other"
url: "https://github.com/material-components/material-web"
repo: "material-components/material-web"
flags: ["unverified"]
risk_notes: "README は maintenance mode で、新しいメンテナーが決まるまで保守中と説明している。"
stars: 11474
forks: 1174
open_issues: 195
size_kb: 52637
language: "SCSS"
created: "2018-03-27"
updated: "2026-11-24"
archived: false
license: "Apache-2.0"
commits_30d: 29
commits_90d: 74
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119782055219503409"]
fetched_at: "2026-11-25T04:17:36.293050+00:00"
---

# Material Web

> 出典の確認日時: 2026-11-25 04:16 UTC ～ 2026-11-25 04:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Material 3 を使った Web Components のライブラリ。README は、美しくアクセシブルな Web アプリの構築を支援すると説明している。

## 目的・背景

- Google のオープンソースデザインシステムである Material 3 に基づくコンポーネントを提供する。

## 依存関係

- README の CDN 例では esm.run から @material/web を読み込み、Roboto フォントを Google Fonts から読み込む。

## 実行条件

- README には、import map と JavaScript モジュールを使って CDN から読み込むビルド不要の HTML 例がある。本番向けのインストールとビルド方法は quick start ガイドを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTML に @material/web/ を esm.run に割り当てる import map を設定し、モジュール内で @material/web/all.js を読み込む。例では md-checkbox、md-radio、md-outlined-text-field、md-outlined-button を配置している。

## 変更履歴

- 2026-12-05: 初回登録
