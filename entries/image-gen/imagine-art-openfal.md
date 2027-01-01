---
name: "OpenFal"
genre: "image-gen"
url: "https://github.com/imagine-art/OpenFal"
repo: "imagine-art/OpenFal"
license: "Apache-2.0"
stars: 19
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-30"
forks: 17
open_issues: 39
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 98412
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、ブラウザーの一部ツールが初回にモデルをダウンロードすると記載。プロバイダー利用には料金が発生する。モデル重みと第三者サービスには各自の条件が適用される。READMEの記述に基づく登録で、独立した実機検証は行っていない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/TheArthiAI/status/2137862369468629448"]
fetched_at: "2026-12-31T23:45:30.317071+00:00"
---

# OpenFal

## 出来ること

- ブラウザーで画像・動画・音声を制作・編集するスタジオ。ランドスケープやピクセルアートの生成、レイヤー画像編集、動画編集、Kokoroによるナレーション、音声編集に対応するとREADMEに記載。ComfyUIを接続したローカル画像生成、ImagineArt・fal・Replicateのプロバイダー利用も案内されている。画像から深度付き3Dレリーフを作成しGLBを書き出す機能も紹介されている。

## 目的・背景

- ブラウザー、ローカルGPU、またはプロバイダーキーを使って、画像・動画・音声を制作するオープンソーススタジオとして公開されている。

## 依存関係

- ソースから起動する場合はNode.js 22.23以降の22.x系列が必要。READMEはDrawflow、Dagre、ONNX Runtime Web、ComfyUI、miniPaint、Omniclip、Three.js、SuperSplatを利用技術として挙げている。ローカルモデル生成にはComfyUI接続を使用し、プロバイダー経由の生成には対応するサービスキーが必要。

## 実行条件

- 配布ZIPを展開して「Start OpenFal」を起動する方法、またはソースからNode.js 22.23以降の22.x系列で起動する方法が記載されている。ソース起動は `git clone https://github.com/imagine-art/OpenFal.git`、`cd OpenFal`、`npm ci && npm start`。Dockerではチェックアウトから `docker compose up --build`。ブラウザー版は公開スタジオへのリンクから利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーのLandscape Studioを開き、`Forest in the mist` を入力して「Make postcard」を選ぶ。seedを変更して再生成し、PNGをダウンロードする。ローカルAI画像生成ではComfyUIを起動し、「Use the best model for my computer」を選ぶ。

## 変更履歴

- 2027-01-01: 初回登録
