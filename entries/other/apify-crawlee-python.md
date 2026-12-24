---
name: "Crawlee for Python"
genre: "other"
url: "https://github.com/apify/crawlee-python"
repo: "apify/crawlee-python"
license: "Apache-2.0"
stars: 9736
language: "Python"
created: "2024-01-10"
updated: "2026-12-23"
forks: 872
open_issues: 166
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 63364
archived: false
flags: ["unverified"]
risk_notes: "READMEは既定設定でもボット対策を回避し「almost human-like」に動作すると主張しているが、独立した検証は確認できない。実環境での有効性は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:20:04.815019+00:00"
---

# Crawlee for Python

## 出来ること

- HTTPクライアントまたはヘッドレスブラウザーを使ったクロール、ページからのデータ抽出、リンクのキュー投入、データ保存を行う。READMEにはBeautifulSoupCrawlerとPlaywrightCrawlerの例がある。

## 目的・背景

- READMEは、クロールとスクレイピングを一貫して扱い、設定で各種動作を調整できるライブラリとして説明している。

## 依存関係

- 追加機能はoptional extrasとして提供される。READMEの全機能インストール例は crawlee[all]。PlaywrightCrawlerを使う場合はplaywright extraとPlaywright依存関係のインストールが必要。BeautifulSoupCrawlerではbeautifulsoup extraが必要。

## 実行条件

- READMEはPython 3.10以上を掲示している。インストール後の確認例として `python -c 'import crawlee; print(crawlee.__version__)'` を示す。Playwright利用時は `playwright install` も実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 全機能を入れる場合は `python -m pip install 'crawlee[all]'`、続けて `playwright install`。CLIを使う場合はuvを用意し、`uvx 'crawlee[cli]' create my-crawler` を実行してテンプレートを選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
