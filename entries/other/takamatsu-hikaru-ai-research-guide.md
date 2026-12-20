---
name: "AI 科研入门指南"
genre: "other"
url: "https://github.com/Takamatsu-Hikaru/AI-Research-Guide"
flags: ["unverified"]
risk_notes: "ライセンスはREADMEから確認できず、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
repo: "Takamatsu-Hikaru/AI-Research-Guide"
stars: 269
forks: 15
open_issues: 1
size_kb: 70206
language: "JavaScript"
created: "2026-10-05"
updated: "2026-11-01"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 58
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Ryrenz/status/2134652296189325544"]
fetched_at: "2026-12-20T21:22:55.443967+00:00"
---

# AI 科研入门指南

## 出来ること

- AIの10研究分野の概説、発展経路、論文カードを閲覧できる。オンライン版には全文検索と展開式Q&Aがあり、論文原文や関連プロジェクトへのリンクを参照できる。

## 目的・背景

- 大学に入ったばかりでAIや研究に関心のある学生向け。最初のAIプロジェクト、論文読解、教員への連絡などの入口を提供する。本文は中国語版と英語版がある。

## 依存関係

- ローカルビルドにはNode.js 22以上が必要。個別パッケージの詳細はREADMEに記載なし。

## 実行条件

- オンライン版は公開サイトから閲覧可能。ローカルではnpmで依存関係をインストールし、ビルドする。OS要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 閲覧は https://takamatsu-hikaru.github.io/AI-Research-Guide/zh/ から。ローカル構築はリポジトリで `npm ci`、`npm run build` を実行し、`public/blog/guide/zh/index.html` または `public/blog/guide/en/index.html` を開く。社団版は `npm run build:uestc`、回帰チェックは `npm test`。

## 変更履歴

- 2026-12-20: 初回登録
