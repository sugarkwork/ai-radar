---
name: "gitropolis"
genre: "other"
url: "https://github.com/Fengzdadi/gitropolis"
repo: "Fengzdadi/gitropolis"
stars: 32
forks: 2
open_issues: 0
size_kb: 53907
language: "JavaScript"
created: "2026-10-20"
updated: "2026-12-31"
archived: false
license: "MIT"
commits_30d: 58
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2126073524074795444"]
fetched_at: "2026-12-31T11:41:08.042979+00:00"
---

# gitropolis

## 出来ること

- Gitリポジトリのファイルを建物、ディレクトリを街区として描き、コミット履歴に沿って表示する。READMEによると、ファイルサイズ・ディレクトリの深さ・import関係などに応じて街の構成を決める。ブラウザーで公開GitHubリポジトリを表示でき、ローカルでは公開・非公開を問わず実行できる。年次表示や画像カードの生成にも対応する。

## 目的・背景

- リポジトリの構造と履歴を、街の成長として視覚的にたどれるようにするプロジェクト。

## 依存関係

- ローカル実行にはNode.js 18以上とgitが必要とREADMEに記載。

## 実行条件

- ブラウザーでは公開GitHubリポジトリを対象に、github.comのURLをgitropolis.devに置き換えて表示する。ローカルでは npx gitropolis /path/to/your/repo を実行する。READMEはローカル実行時にコードが端末外へ出ないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開リポジトリはURLの github.com を gitropolis.dev に置き換える。ローカルのリポジトリは npx gitropolis /path/to/your/repo で表示する。年次表示は npx gitropolis . --year、ブラウザーを開かずカードを生成する例は npx gitropolis . --year 2026 --card year.png。

## 変更履歴

- 2026-12-31: 初回登録
