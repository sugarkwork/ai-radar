---
name: "OpenKrea"
genre: "image-gen"
url: "https://github.com/imagine-art/OpenKrea"
repo: "imagine-art/OpenKrea"
license: "Apache-2.0"
language: "JavaScript"
archived: false
stars: 19
forks: 17
open_issues: 56
size_kb: 35098
created: "2026-12-26"
updated: "2026-12-30"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/TheArthiAI/status/2137833173673492510"]
fetched_at: "2026-12-31T23:05:09.916172+00:00"
---

# OpenKrea

## 出来ること

- ブラウザー上で描画、画像編集、背景削除、ピクセルアート生成、レイヤーのアニメーション、動画のトリミング・色調整・字幕追加、SVG書き出しができる。フィルター、字幕、出力をつないだ画像ワークフローを作成して再利用できる。画像・動画生成は、ブラウザー内、別途導入するComfyUIなどのローカルモデル、またはImagineArt・fal・Replicateなどのプロバイダーを利用する構成が記載されている。

## 目的・背景

- ImagineArtによるオープンソースのブラウザースタジオ。描画・編集・アニメーションと、再利用可能な画像ワークフローの作成を目的としている。

## 依存関係

- ソースから実行する場合はGit、Node.js 22.23以降、npmが必要。Docker実行方法もREADMEに記載。ローカルモデル生成には別途導入したモデルとローカルランナーを接続する。プロバイダー生成にはプロバイダーキーを利用する。

## 実行条件

- ブラウザー版はREADME記載のスタジオを開いて利用する。ダウンロード版はmacOS、Windows、Linux向けで、展開後に「Start OpenKrea」を起動し、作業中はランチャーのウィンドウを開いたままにする。ソース実行は `npm ci` の後に `npm run dev`。ブラウザーモデルは初回にファイルをダウンロードする場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、Realtimeを開き、求められた場合は「Use browser filters」を選び、「Examples → Poppies」を開く。Bで描画し、Risoを試して「Export → Preview」からPNGを書き出す。レイヤーを保持する編集可能なプロジェクトは「Project → Download editable project」から保存する。

## 変更履歴

- 2027-01-01: 初回登録
