---
name: "Resource Radar（资源雷达）"
genre: "other"
url: "https://github.com/ZiChuanLan/Resource-radar"
repo: "ZiChuanLan/Resource-radar"
license: "MIT"
stars: 6743
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-31"
forks: 761
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 19396
archived: false
flags: ["unverified"]
risk_notes: "投稿本文はデータソースを63件と説明しているが、添付READMEは内蔵116件、既定で厳選有効67件と記載している。対象時点や集計条件の違いは不明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/shenxiankk/status/2126448733550502166"]
fetched_at: "2027-01-01T23:50:39.855442+00:00"
---

# Resource Radar（资源雷达）

## 出来ること

- 開発者コミュニティ、ゲーム配信元、ソフトウェア配布サイト、GitHub、Reddit、Bluesky、Telegram、自作RSSなどの情報を収集し、ルールによる初期選別、AIによる意味分類、カテゴリ別のWeb表示、条件別の通知に振り分ける。READMEには内蔵116ソース、既定で厳選有効67ソースとある。Telegramへの即時通知、まとめ通知、日次ピックアップにも対応すると記載。

## 目的・背景

- 複数の情報源を横断して収集・分類し、利用者の興味や通知条件に応じて閲覧・配信する自ホスト型の情報集約ワークベンチ。READMEでは無料情報に加えて、セール、オープンソース、ニュースなども扱う構成を説明している。

## 依存関係

- READMEはNode.js 22.5以上を掲示し、Dockerイメージはnode:24-alpineと内蔵node:sqliteを使用すると説明している。AI設定にはAI_BASE_URL、AI_API_KEY、AI_MODELがあり、Telegram通知にはBot TokenとChat IDの設定が必要。特定のAIプロバイダーはREADMEから確定できない。

## 実行条件

- Dockerを使う場合、README掲載の例ではポート8788をローカルホストに公開し、データ用ディレクトリをコンテナの/dataへマウントする。管理区画の保護にはADMIN_TOKENを設定する。Telegram通知を使うにはPUSH_CHANNELとTelegram認証情報が必要。Cloudflare保護対象のサイト収集ではFlareSolverrのURLが必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例では、zichuanlan/freebie-radar:latestを起動し、ポート8788を公開、データディレクトリを/dataへマウント、TZとADMIN_TOKENを設定する。Composeを使う手順は、公式リポジトリをcloneし、.env.exampleから.envを作成して設定後、docker compose pullとdocker compose up -dを実行する。

## 変更履歴

- 2027-01-02: 初回登録
