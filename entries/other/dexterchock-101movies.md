---
name: "101Movies"
genre: "other"
url: "https://github.com/dexterchock/101movies"
repo: "dexterchock/101movies"
license: "AGPL-3.0"
stars: 888
language: "TypeScript"
created: "2026-07-04"
updated: "2026-12-27"
forks: 73
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14520
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるHLS対応とSamsung Tizen 4.0での動作は、提供されたREADMEでは確認できない。READMEは旧型スマートTV全般への対応をうたうが、機種別の検証条件は記載されていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2130825573689598293"]
fetched_at: "2026-12-28T06:50:05.458792+00:00"
---

# 101Movies

## 出来ること

- READMEでは、映画・TV・アニメの閲覧、TMDBのトレンド・ランキング・検索、複数シーズンの統合、再生位置の記録、端末間同期、視聴パーティー、広告フィルタリングを機能として説明している。プレイヤー機能としてデスクトップでのシーク時プレビュー、サラウンド音声のアップミックス、リアルタイムの映像補正も記載されている。これらはREADMEに記載された機能説明で、独立した動作検証結果ではない。

## 目的・背景

- 作者は、作品ごとに別の配信サービスへ加入する状況への問題意識から開発したとREADMEで説明している。リポジトリにはフロントエンドUI、メタデータ補助機能、プレイヤーユーティリティを含み、動画ファイルや第三者の配信ソースはホスト・同梱しないと記載されている。

## 依存関係

- ローカル実行にはNode.js 22以上とTMDB APIキーが必要。READMEの設定例ではVODサイトのJSON設定も用意している。VODプロキシ用シークレットと弾幕API URLは任意項目として示されている。

## 実行条件

- README記載の基本手順は、依存パッケージをインストールし、`.env`に`TMDB_API_KEY`と必要に応じた`VOD_SITES_JSON`を設定して、開発サーバーを起動すること。コマンドは`npm install`、`npm run dev`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上を用意する。2. リポジトリで`npm install`を実行する。3. `.env`を作成してTMDB APIキーを設定し、利用する場合はVODサイト設定も記入する。4. `npm run dev`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
