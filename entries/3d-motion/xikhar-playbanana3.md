---
name: "playbanana3"
genre: "3d-motion"
url: "https://github.com/xikhar/playbanana3"
repo: "xikhar/playbanana3"
license: "MIT"
stars: 470
language: "JavaScript"
created: "2026-12-08"
updated: "2026-12-09"
forks: 49
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 198839
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・制約は作者の説明で、独立した実機検証は未実施。画像からの再構成は単一視点に基づき、未観測面がなく、広い角度での視点変更では形状が裂ける場合がある。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133899579523481820"]
fetched_at: "2026-12-24T06:30:18.836217+00:00"
---

# playbanana3

## 出来ること

- 画像と深度マップから3Dシーンを再構成し、メッシュまたは点群として表示。視点操作、再ライティング、ボールやペイントの演出、懐中電灯を利用できます。再構成した表面は法線と頂点カラーを含むGLBとして書き出し、BlenderまたはglTFビューアーで開けるとREADMEに記載されています。

## 目的・背景

- 単一画像を、視点を動かしたり照明を変えたりできる3Dシーンに変換するブラウザーツールです。READMEでは、画像と深度マップを必須とし、法線・セグメント・背景マップは任意としています。

## 依存関係

- READMEにはローカル実行手順として `npm install` が記載されています。個別の依存パッケージや必要な実行環境の詳細はREADMEに記載されていません。

## 実行条件

- ブラウザーで動作し、表示時にサーバーやモデル呼び出しは不要とREADMEに記載されています。ローカルでは `npm install` の後に `npm run dev` を実行します。静的サイトは `npm run build` で `dist/` に生成されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、`npm install`、`npm run dev` の順に実行してブラウザーで開きます。付属サンプルを選ぶか、同じ視点の画像と深度マップをページへドラッグします。画像と深度が必須で、法線などは任意です。

## 変更履歴

- 2026-12-24: 初回登録
