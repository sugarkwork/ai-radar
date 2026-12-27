---
name: "Product Launch Film"
genre: "3d-motion"
url: "https://github.com/flowith-ai/product-launch-film"
repo: "flowith-ai/product-launch-film"
stars: 25
forks: 3
open_issues: 0
size_kb: 18176
language: "JavaScript"
created: "2026-12-08"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2131094096907264348"]
fetched_at: "2026-12-27T23:41:35.541451+00:00"
---

# Product Launch Film

## 出来ること

- アプリやオンラインサービスの実際の画面をガラスパネル上に再構成し、そのサービスを表す3D空間に配置したローンチ映像をコードで制作するテンプレートです。READMEによると、Blender Pythonが3Dプレートを作り、HTML/JavaScriptとthree.jsが画面・文字を描画し、ffmpegが映像を組み立てます。英語・中国語の例、15秒のティーザー、6秒のバンパーも記載されています。

## 目的・背景

- 映像編集タイムラインを使わず、各ショットをPythonスクリプトまたはWebページとして構成する制作方法を示しています。サンプルは架空の音楽サービス「Tonnari」を題材に、サービスの機能を表す場所を3D世界として表現しています。

## 依存関係

- README記載の実行条件はNode.js 22以上、ffmpeg、Chrome（または `npm run chrome`）。`contrast.py` と `beats.py` にはPython 3とnumpyが必要です。3Dプレートを自分でレンダリングする場合はBlender 5.3が必要です。READMEはmacOSのApple siliconでテストしたと述べています。

## 実行条件

- READMEのQuick startでは、リポジトリを取得して `npm install`、Chromeの準備、`npm run plates`、`npm run ui`、`npm run film -- --lang en` の順に実行します。英語版の出力例は `out/film-en.mp4` です。プレートを自分で変更・レンダリングする場合はBlenderのコマンド例が別途記載されています。これらはREADMEに記載された手順で、独立した実行確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、Node.js 22以上、ffmpeg、Chromeを用意して `npm install` を実行します。続けて `npm run chrome`（既存のChromeを使う場合は省略可）、`npm run plates`、`npm run ui`、`npm run film -- --lang en` を実行します。READMEでは、配布済みプレートを使う手順と、Blender 5.3でプレートを再レンダリングする手順を分けています。

## 変更履歴

- 2026-12-27: 初回登録
