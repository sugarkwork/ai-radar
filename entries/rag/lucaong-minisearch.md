---
name: "MiniSearch"
genre: "rag"
url: "https://github.com/lucaong/minisearch"
repo: "lucaong/minisearch"
license: "MIT"
stars: 6241
language: "TypeScript"
created: "2018-09-17"
updated: "2025-09-16"
forks: 183
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5628
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:44:40.633766+00:00"
---

# MiniSearch

## 出来ること

- JavaScript製のインメモリ全文検索エンジン。完全一致、prefix検索、fuzzy検索、フィールドのboost、検索候補の提示、検索結果のランキングに対応し、文書の追加・削除ができる。READMEではNode.jsとブラウザーで利用でき、ローカルメモリ上のインデックスによりオフライン動作とネットワーク遅延のない検索が可能と説明されている。

## 目的・背景

- データセット全体をプロセスメモリに保持できる用途向け。READMEは、Web・モバイルアプリで入力中に結果を返す検索を主な利用例として挙げている。元投稿者はMiniSearchを含む複数のGitHubリポジトリをつないで、ブラウザー内でローカル文書を検索する個人構成を作ったと述べている。これは投稿者の説明であり、READMEによる統合構成の確認ではない。

## 依存関係

- READMEでは外部依存関係なしと説明されている。

## 実行条件

- JavaScript環境で利用し、READMEではNode.jsおよびブラウザーに対応するとされる。データをプロセスメモリに保持できる規模が想定されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `npm install minisearch` を実行し、`import MiniSearch from 'minisearch'` または `require('minisearch')` で読み込む。`new MiniSearch({ fields: ['title', 'text'], storeFields: ['title', 'category'] })` のように索引対象・結果に保存するフィールドを指定し、`addAll(documents)` で文書を登録、`search('zen art motorcycle')` で検索する。READMEには `prefix: true`、`fuzzy: 0.2`、`boost`、`filter` を指定する例もある。

## 変更履歴

- 2026-12-20: 初回登録
