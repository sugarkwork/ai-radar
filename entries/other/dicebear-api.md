---
name: "DiceBear API"
genre: "other"
url: "https://github.com/dicebear/api"
repo: "dicebear/api"
stars: 149
forks: 52
open_issues: 1
size_kb: 1816
language: "JavaScript"
created: "2021-02-20"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 33
commits_90d: 51
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2124405018577048026"]
fetched_at: "2026-12-26T21:24:24.231155+00:00"
---

# DiceBear API

## 出来ること

- DiceBearのアバターサービスを自前のインフラで提供します。seed文字列からアバターを生成し、SVG、PNG、JPEG、WebP、AVIF、JSONで返せます。READMEにはスタイル一覧、画像生成、ヘルスチェックなどのエンドポイントと、任意で有効化するMCPエンドポイントが記載されています。

## 目的・背景

- READMEによると、seedにユーザー名・メールアドレス・ユーザーIDを使う場合、自前インスタンスではそれらの識別子を自分のサーバー内に保ち、利用者のブラウザーから第三者サーバーへの接続を避けられます。READMEは、同じseedから同じアバターが生成され、応答をキャッシュできるとも説明しています。

## 依存関係

- Dockerを使う手順と、Dockerを使わずにNode.jsで起動する手順があります。後者はNode.js 22以上が必要とREADMEに記載されています。

## 実行条件

- Dockerの場合はREADME記載の `docker run --tmpfs /run --tmpfs /tmp -p 3000:3000 dicebear/api:4` で起動できます。Dockerを使わない場合はリポジトリを取得し、`npm install`、`npm run build`、`npm start` の順に実行します。ポート、ホスト、ワーカー数、対応するDiceBearのバージョンなどは環境変数で設定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerが利用できる環境で `docker run --tmpfs /run --tmpfs /tmp -p 3000:3000 dicebear/api:4` を実行します。READMEには、Dockerを使わない場合のNode.js 22以上を前提にした手順もあります。

## 変更履歴

- 2026-12-26: 初回登録
