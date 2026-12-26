---
name: "OpenCities"
genre: "other"
url: "https://github.com/william-wei-zhu/opencities"
repo: "william-wei-zhu/opencities"
license: "MIT"
stars: 114
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-26"
forks: 70
open_issues: 143
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 457671
archived: false
flags: ["unverified"]
risk_notes: "READMEは都市データの大半がODbLと説明しているが、場所ごとのデータ条件は一律とは限らない。利用時は対象データとクレジット・改変共有条件を確認すること。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/BeyondTheBoxCN/status/2136658276272243128"]
fetched_at: "2026-12-26T20:22:22.794832+00:00"
---

# OpenCities

## 出来ること

- 実在する都市・町・国立公園の3Dマップを表示し、Webページへ埋め込める。README記載の例では`mountCity`で場所を指定し、ズーム、回転、傾き、移動、建物選択、天候、時刻の操作やクリック通知を利用できる。街区・建物などの追加や既存データの改善も案内されている。

## 目的・背景

- 都市や公園を共通のビューアで扱い、地図データを追加・共有できる3Dマップを目指す。READMEによると、道路・水域・建物外形はOpenStreetMap由来。多くの壁色や窓パターンは各地域で一般的な表現で、個々の建物の記録ではない。建物高さは地域により公的レーザースキャン、地図記録、推定など出典が異なる。

## 依存関係

- ローカル実行ではNode.js 22以降とnpmを使用する。README記載の手順は`npm install`後に開発サーバーを起動する。埋め込み例は`opencities.dev`と地図ファイル配信用の`maps.opencities.dev`を読み込む。

## 実行条件

- リポジトリをcloneして依存関係をインストールし、`npm run dev`で起動する。新しい場所の生成は`npm run new -- "Hanover, New Hampshire"`、検査は`npm run check`。READMEはNode 22以降を要求し、ストレージやAPIキーは不要と説明する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存サイトに埋め込む場合、README例のように`https://opencities.dev/opencities.js`から`mountCity`をimportし、`mountCity("#city", { place: "us/chicago" })`を呼び出す。CSPで読み込み先を制限するサイトでは`https://opencities.dev`と`https://maps.opencities.dev`を許可する。自己ホストする場合はNode 22以降でclone、`npm install`、`npm run dev`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
