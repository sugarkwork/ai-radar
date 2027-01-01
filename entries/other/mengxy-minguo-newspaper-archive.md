---
name: "百年前的今天 · 民国历史报纸档案（1911–1949）"
genre: "other"
url: "https://github.com/mengxy/minguo-newspaper-archive"
flags: ["unverified"]
risk_notes: "READMEによるとOCR結果は全量の人手校正を経ていない。切り抜き精度などの数値はREADME記載の作者報告で、独立検証は確認していない。"
repo: "mengxy/minguo-newspaper-archive"
stars: 77
forks: 6
open_issues: 0
size_kb: 3260
language: "JavaScript"
created: "2026-12-08"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 28
commits_90d: 28
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bkdgiffug/status/2138894995369189450"]
fetched_at: "2027-01-01T19:44:28.212457+00:00"
---

# 百年前的今天 · 民国历史报纸档案（1911–1949）

## 出来ること

- READMEでは、民国期の新聞画像を収集し、OCRで全文を転記、AIで記事領域を切り出し、日付や記事種別で整理して検索・閲覧できる史料アーカイブを提供すると説明している。新聞紙面の画像とOCRテキストを対照して読めるほか、日付をまたぐ全文検索や歴史地図も備える。

## 目的・背景

- 1911–1949年の新聞を検索可能な史料として整理し、100年前の同日の紙面や過去の記事を閲覧できるようにするプロジェクト。READMEは、対象期間の新聞を継続的に補充中で、全期間・全紙の収集完了を意味しないと明記している。

## 依存関係

- README記載の主な構成はNode.js、Playwright、PaddleOCR-VL、SQLite FTS5、Cloudflare WorkersとD1。OCRはローカル実行環境がない場合にクラウドVLMへフォールバックすると説明されている。

## 実行条件

- Node.js 22.5以上を推奨（SQLite索引を使わない場合は下げられるとREADMEに記載）。導入手順では npm install、npx playwright install chromium、.env.exampleから.envを作成する。ローカルPaddleOCR-VLはApple Silicon Mac向けのPaddle Python環境とMLX Python環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得後、READMEのQuick Startに従い Node.js環境で npm install と npx playwright install chromium を実行し、.env.exampleを.envへコピーして設定する。

## 変更履歴

- 2027-01-01: 初回登録
