---
name: "shot-scraper"
genre: "other"
url: "https://github.com/simonw/shot-scraper"
repo: "simonw/shot-scraper"
license: "Apache-2.0"
stars: 2649
language: "Python"
created: "2022-03-08"
updated: "2026-12-07"
forks: 141
open_issues: 67
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 519
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2123845329036722446"]
fetched_at: "2026-12-26T03:57:22.979631+00:00"
---

# shot-scraper

## 出来ること

- 公式READMEによると、Webサイトのスクリーンショット取得、動画デモの記録、JavaScriptを使ったサイトのスクレイピングができるCLIツール。READMEにはGitHub Actionsでスクリーンショットを取得するテンプレートや、定期更新するスクリーンショットの利用例も案内されている。

## 目的・背景

- READMEでは、Playwrightを基盤とするドキュメント向け自動スクリーンショットツールとして背景記事を案内している。

## 依存関係

- PythonのpipでCLIをインストールし、続けて `shot-scraper install` で必要なブラウザーをインストールする手順がREADMEに記載されている。

## 実行条件

- READMEに記載された導入手順は `pip install shot-scraper` と `shot-scraper install`。対応OSや必要なPythonのバージョンは、添付READMEには記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install shot-scraper` を実行する。
2. `shot-scraper install` で必要なブラウザーをインストールする。
3. `shot-scraper https://datasette.io/` のようにURLを指定する。READMEの例では `datasette-io.png` が作成される。

## 変更履歴

- 2026-12-26: 初回登録
