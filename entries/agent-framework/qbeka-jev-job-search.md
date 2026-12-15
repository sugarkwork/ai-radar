---
name: "jev-job-search"
genre: "agent-framework"
url: "https://github.com/qbeka/jev-job-search"
repo: "qbeka/jev-job-search"
license: "MIT"
stars: 418
language: "TypeScript"
created: "2026-10-02"
updated: "2026-12-07"
forks: 79
open_issues: 1
commits_30d: 24
commit_cadence: "daily"
commits_90d: 100
size_kb: 851
archived: false
flags: []
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2121596592134160816"]
fetched_at: "2026-12-15T15:34:07.788527+00:00"
---

# jev-job-search

## 出来ること

- 学生・新卒向けの求人検索と応募支援ツール。`/discover`で公開求人一覧や企業の求人ページを読み、適合度を評価する。`/apply`では求人ごとにChromeウィンドウを開いてフォームを入力し、ページから回答を読み戻して確認したうえで、利用者が承認した応募を送信する。完了できないフォームは理由とともに保留する。

## 目的・背景

- 作者は、自身のソフトウェア職探しで使う応募書類作成の自動化ツールとして説明している。READMEには、作者本人が複数の求人サイトで100件を10分未満で応募し、JEVの費用は約1ドルだったとの報告がある。これはREADMEに記載された作者の報告であり、独立した実測として確認された結果ではない。

## 依存関係

- README記載のセットアップ要件はNode.js 22以上、Google Chrome、コーディングエージェント、JEVキー。文章作成には既定でClaude Codeを使い、Claude API、Codex CLI、OpenAI互換のサービスなどを選べると説明されている。

## 実行条件

- READMEではmacOS、Linux、Windowsに対応と記載。LinuxとWindowsはCIで実ブラウザーおよび各OSのシークレットストアを使ったテストが行われている一方、作者は各OSのデスクトップで一連の実行をしていないと明記している。Chromeを起動し、利用者が内容を確認できる状態で使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上、Google Chrome、コーディングエージェントを用意し、JEVキーを取得する。
2. `git clone https://github.com/qbeka/jev-job-search`、`cd jev-job-search`、`npm install`を実行する。
3. プロジェクトフォルダーでエージェントを開き、`/setup`を実行する。READMEによれば、セットアップはプロフィール作成やフォームのリハーサルを行い、送信前の応募を用意する。
4. `/discover`で求人を探し、`/apply`で応募フォームを入力・確認する。送信には利用者の承認が必要。

## 変更履歴

- 2026-12-15: 初回登録
