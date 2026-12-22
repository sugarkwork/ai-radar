---
name: "Comicgen"
genre: "coding-agent"
url: "https://github.com/gramener/comicgen"
repo: "gramener/comicgen"
license: "MIT"
stars: 616
language: "JavaScript"
created: "2019-04-27"
updated: "2024-04-07"
forks: 97
open_issues: 45
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 157764
archived: false
flags: ["unverified"]
risk_notes: "READMEには実行環境の対応バージョンや対応自然言語の説明がありません。実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:43:48.608851+00:00"
---

# Comicgen

## 出来ること

- キャラクターを選んでSVG画像として保存し、編集ソフトに挿入できます。npmパッケージとしてNode.jsアプリに組み込めるほか、REST APIやHTMLの`<comic-gen>`要素からキャラクター画像を表示できます。

## 目的・背景

- READMEでは、絵を描く技能がなくてもコミックを作り、コミックを使ってストーリーを伝えるためのツールとして紹介されています。

## 依存関係

- READMEにある実行手順はnpmを使う方法とDockerを使う方法です。Node.jsアプリへの組み込み例では`comicgen` npmパッケージを使用します。

## 実行条件

- npmの場合は`npm install -g comicgen`の後に`comicserver`を実行してサーバーを起動します。Dockerの場合は`docker run -p3000:3000 -it gramener/comicgen`を実行します。READMEにはNode.js、Dockerの対応バージョンや詳細な動作環境は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーでComicgenを使う場合は、README記載のサイトでキャラクターを選び、画像をSVGとして保存します。Node.jsアプリでは`npm install comicgen`を実行し、`require("comicgen")`からキャラクター名、感情、ポーズを指定してSVG文字列を取得します。

## 変更履歴

- 2026-12-22: 初回登録
