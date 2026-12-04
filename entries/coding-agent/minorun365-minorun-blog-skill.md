---
name: "minorun-blog-skill"
genre: "coding-agent"
url: "https://github.com/minorun365/minorun-blog-skill"
repo: "minorun365/minorun-blog-skill"
license: "Apache-2.0"
stars: 19
language: "Python"
created: "2026-11-29"
updated: "2026-11-29"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2024
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/minorun365/status/2127139208460660746"]
fetched_at: "2026-11-30T08:35:32.326939+00:00"
---

# minorun-blog-skill

## 出来ること

- 技術ブログの構成、文章、図の作り方をAIエージェントに伝えるスキルを提供します。記事の構成や語り口、AIらしく見える表現の修正、図の設計・検査に関する資料と、記事・図を検査するスクリプト、見本の記事や図が含まれます。記事向けの検査はPython 3で動作するとREADMEに記載されています。

## 目的・背景

- 作者は、AIにブログを書かせると情報量に偏り、太字の箇条書きや決め台詞が並びがちだとして、自身の記事執筆でエージェントに繰り返し伝えた修正方法を規則と検査スクリプトにまとめています。Qiitaを中心に、Zenn、note、会社ブログにも使えると説明しています。

## 依存関係

- 記事の検査スクリプトにはPython 3が必要です。図の検査と撮影にはNode.js、Google Chrome、puppeteer-coreが必要とREADMEに記載されています。

## 実行条件

- ClaudeデスクトップアプリのCodeタブまたはClaude CodeにリポジトリURLを渡して導入を依頼する方法がREADMEに記載されています。記事検査は導入後のスキルディレクトリでPython 3を使って実行します。図の検査・撮影では、グローバルに導入したpuppeteer-coreを参照するためNODE_PATHを設定してNode.jsスクリプトを実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ClaudeデスクトップアプリのCodeタブまたはClaude Codeに「https://github.com/minorun365/minorun-blog-skill のスキルを入れて」と依頼します。導入後、新しいセッションでブログ記事の作成を依頼します。記事の検査はcheck-phrases.py、check-density.py、check-commas.py、check-story.pyをPython 3で実行します。図も扱う場合はREADMEの手順に従ってNode.js、Chrome、puppeteer-coreを用意し、NODE_PATHを設定して図の検査・撮影スクリプトを実行します。

## 変更履歴

- 2026-12-04: 初回登録
