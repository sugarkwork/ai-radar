---
name: "chinese-poetry-api"
genre: "other"
url: "https://github.com/palemoky/chinese-poetry-api"
repo: "palemoky/chinese-poetry-api"
license: "GPL-3.0"
stars: 3839
language: "Go"
created: "2025-12-08"
updated: "2026-12-01"
forks: 509
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 13589
archived: false
flags: ["unverified"]
risk_notes: "収録件数、検索・変換機能、性能などはREADMEの記載に基づき、独立した実測は未確認。README記載の依存条件として、SQLite FTS5検索にはsqlite_fts5ビルドタグが必要。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ruyi3699/status/2121682074797064269"]
fetched_at: "2026-12-16T02:46:35.925960+00:00"
---

# chinese-poetry-api

## 出来ること

- READMEによると、唐詩・宋詞・元曲など近40万首を収録する中国古詩詞APIサービス。REST、GraphQL、MCPを提供し、全文・タイトル・本文・作者検索、作者・朝代・体裁による分類、ランダム取得、簡体字と繁体字の切替に対応すると説明されている。意味検索はオプションで、ベクトルファイルと埋め込みAPIが必要。

## 目的・背景

- READMEでは、既存の中国古詩詞データセットを基にしたAPIサービスとして説明されている。データは修正を加えたpalemoky/chinese-poetryのfix-typoブランチを使用すると記載。

## 依存関係

- READMEによると、全文検索にはSQLite FTS5拡張が必要。直接Goコマンドでビルド・テストする場合はsqlite_fts5タグを指定する。意味検索を使う場合は対応するベクトルファイルとOpenAI互換のembeddings APIが必要で、Ollama利用例ではbge-m3を指定している。

## 実行条件

- README記載のDocker起動例は `docker run -d -p 1279:1279 palemoky/chinese-poetry-api:latest`。Docker以外ではMakefileのbuild、process-data、run-serverコマンドが案内されている。Gitで取得する場合はsubmoduleを含めるため `git clone --recurse-submodules --depth=1 https://github.com/palemoky/chinese-poetry-api.git` を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを用いる場合、README記載のコマンド `docker run -d -p 1279:1279 palemoky/chinese-poetry-api:latest` で起動する。検索APIを直接Goコマンドで扱う構成では、READMEの注意に従い `sqlite_fts5` ビルドタグを指定する。

## 変更履歴

- 2026-12-16: 初回登録
