---
name: "Wiki3D"
genre: "other"
url: "https://github.com/pshenok/Wiki3D"
repo: "pshenok/Wiki3D"
flags: ["unverified"]
risk_notes: "READMEでは初期段階の教育用プロトタイプと説明されています。建築・生物・天候・天体・機械などのモデルは簡略化や模式化を含み、記載された説明の正確性はREADME内でも専門家による確認を募っています。"
stars: 18
forks: 0
open_issues: 28
size_kb: 48606
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2136460453303947438"]
fetched_at: "2026-12-26T04:07:49.926858+00:00"
---

# Wiki3D

## 出来ること

- READMEによると、分野別に検索できる3D百科事典です。モデルを回転・拡大して見たり、記事を読んだり、複数モデル間のガイド付き学習ルートをたどったりできます。README記載のVersion 0.10.0の収録数は、621のインタラクティブモデル、2,144の記事、68のガイド付きルートです。

## 目的・背景

- READMEは、触って探索できるオープンな3D百科事典と説明しています。人体、工学、宇宙、数学などの題材を扱う教育用プロトタイプです。

## 依存関係

- READMEでは、リポジトリの内容をそのまま実行でき、パッケージのインストール、アカウント、APIキーは不要としています。モデル表示にはThree.jsを使い、WebGL 2がない端末向けのソフトウェア描画にも対応すると記載されています。

## 実行条件

- README記載のローカル起動方法は、リポジトリのルートから `python3 -m http.server 8000 --directory docs --bind 127.0.0.1` を実行し、ブラウザーで開く方法です。ES modulesとモデル読み込みにはHTTPが必要です。チェック実行にはNode.js 22以上とあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリのルートで `python3 -m http.server 8000 --directory docs --bind 127.0.0.1` を実行してサイトを開きます。ドラッグで回転、ホイールまたはピンチで拡大縮小できます。

## 変更履歴

- 2026-12-26: 初回登録
