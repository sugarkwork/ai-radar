---
name: "illustrate"
genre: "3d-motion"
url: "https://github.com/boraiks/illustrate"
repo: "boraiks/illustrate"
license: "MIT"
stars: 417
language: "Python"
created: "2026-12-23"
updated: "2027-01-01"
forks: 50
open_issues: 1
commits_30d: 86
commit_cadence: "daily"
commits_90d: 86
size_kb: 51626
archived: false
flags: ["unverified"]
risk_notes: "READMEではClaude CodeとAntigravityでのテスト、Codexでの一度の試行を作者が報告しています。独立した動作確認ではありません。Codexでのブラウザー確認修正は、READMEによるとCodex自体では未試行です。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2138847684165620025"]
fetched_at: "2027-01-02T02:27:52.734658+00:00"
---

# illustrate

## 出来ること

- 機械や身体器官について説明するページを作り、図を動かす、切り開いて内部を見る、回転させるといった操作を加えるエージェントスキルです。READMEにはエンジン、ポンプ、心臓などの作例が挙げられています。

## 目的・背景

- 対象の仕組みを説明するページと、操作できる図を一緒に作るためのスキルです。投稿はモーションデザイン用途として紹介していますが、READMEに記載された用途は機械・身体器官の解説ページ作成です。

## 依存関係

- READMEによるとPython 3が必要で、Pythonパッケージは不要です。エージェントがページを確認する用途にはChromeまたはEdgeが必要とされています。

## 実行条件

- READMEにはWindows、macOS、Linux向けの同じ導入コマンドが記載されています。Codexでは書き込み可能な実行モードが必要になる場合があり、ページ参照用のquotes.pyはWebページを読み、look.pyはChromeまたはEdgeを起動します。ブラウザー確認のためにサンドボックス外での実行許可が必要となる場合がある、とREADMEは説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象エージェントのスキルフォルダーにGitHubリポジトリをcloneし、エージェントに「illustrate a water pump」のように依頼します。READMEにはClaude Code、Codex、Antigravity向けのclone先と、npx skills add boraiks/illustrateを使う導入方法も記載されています。

## 変更履歴

- 2027-01-02: 初回登録
