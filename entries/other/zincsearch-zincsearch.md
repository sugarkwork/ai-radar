---
name: "ZincSearch"
genre: "other"
url: "https://github.com/zincsearch/zincsearch"
flags: ["unverified"]
risk_notes: "元投稿はログ検索を紹介しているが、READMEはアプリ内検索を主用途とし、ログ検索にはOpenObserveの検討を推奨している。Kibanaは非対応。取得済みメタデータではリポジトリはアーカイブ済み。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "zincsearch/zincsearch"
stars: 17910
forks: 779
open_issues: 44
size_kb: 12138
language: "Go"
created: "2021-12-02"
updated: "2026-09-16"
archived: true
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136154185389244477"]
fetched_at: "2026-12-25T05:31:33.491247+00:00"
---

# ZincSearch

## 出来ること

- 全文検索用の索引作成、単一レコード・一括データの取り込み、検索、集計ができるとREADMEは説明している。React製の検索UIと認証を備え、索引はディスクに保存する。

## 目的・背景

- アプリやWebサイトに検索機能を組み込む用途を想定している。作者はElasticsearchより運用を簡素化する目的で開発したと説明している。高可用性はREADMEの比較表では非対応。

## 依存関係

- READMEによるとGo、Gin、Reactを使用し、索引ライブラリにはblugeのriotフォークを利用する。配布バイナリにはWeb UIが組み込まれている。

## 実行条件

- 複数プラットフォーム向けの単一バイナリを配布するとREADMEに記載されている。CIの対象はLinux、macOS、Windows。Elasticsearch互換性の明記は単一レコード・一括取り込みAPIに限られ、Kibanaは非対応。具体的な最低要件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから対象環境用のバイナリを選び、公式Quickstartに従って起動する。組み込みWeb UIで検索する。READMEには具体的な起動コマンドの記載がなく、手順の詳細はhttps://zincsearch-docs.zinc.dev/quickstart/を参照する。

## 変更履歴

- 2026-12-25: 初回登録
