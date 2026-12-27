---
name: "KeepTrack"
genre: "other"
url: "https://github.com/thkruz/keeptrack.space"
repo: "thkruz/keeptrack.space"
license: "AGPL-3.0"
stars: 1653
language: "TypeScript"
created: "2016-12-21"
updated: "2026-12-27"
forks: 216
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1230486
archived: false
flags: ["unverified"]
risk_notes: "軌道位置はブラウザーによる実時間観測ではなく軌道データに基づく計算。予測はデータの出典・鮮度と伝播モデルに依存する。既定のアプリはカタログ等をネットワーク取得し、オフライン利用には必要なデータと素材の事前準備が必要。ホスト版には非公開Proモジュールの商用機能が含まれ、機能の利用可否はビルドとアカウントによって異なる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125061593348325724"]
fetched_at: "2026-12-27T21:07:31.247427+00:00"
---

# KeepTrack

## 出来ること

- ブラウザーで衛星、宇宙ごみ、太陽系を可視化する。READMEによると、衛星カタログを名前またはNORAD IDで検索して軌道データを確認でき、軌道経路・地上軌跡・異なる時刻の衛星位置を表示できる。センサーのカバー範囲を可視化し、視線角と通過を計算する。独自の軌道データの読み込み、打ち上げ・破砕シミュレーション、Walkerコンステレーション生成にも対応する。地球・プラネタリウム・太陽系の表示を切り替えられ、スマートフォン向けのタッチレイアウトもある。

## 目的・背景

- READMEは、軌道やセンサー通過を調べ、衛星デモを作成するためのブラウザベースの可視化アプリと説明している。軌道位置はブラウザーによる実時間観測ではなく軌道データから計算される。

## 依存関係

- README記載の主な技術・依存要素はTypeScript、WebGL 2、OOTK、Web Workers、Materialize CSS。ビルドにはRspackを使用する。

## 実行条件

- ローカル実行にはNode.js 24以上、pnpm 10以上、Git、およびWebGL 2対応ブラウザーが必要。初回ビルド時にネットワーク接続が必要で、既定のカタログはapi.keeptrack.spaceから取得する。オフライン利用には必要なデータと素材を事前に準備する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone --filter=blob:none https://github.com/thkruz/keeptrack.space`、`cd keeptrack.space`、`git submodule update --init --recursive -- src/engine/ootk`、`corepack enable`、`pnpm install --frozen-lockfile`、`pnpm start`。起動後、初回ビルド完了を待ってブラウザーで開く。READMEは公開サブモジュールだけを初期化するよう指定し、全サブモジュール初期化では非公開Proリポジトリの取得も試みると記載している。

## 変更履歴

- 2026-12-27: 初回登録
