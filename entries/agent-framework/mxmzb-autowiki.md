---
name: "autowiki"
genre: "agent-framework"
url: "https://github.com/mxmzb/autowiki"
repo: "mxmzb/autowiki"
stars: 6
forks: 0
open_issues: 0
size_kb: 540
language: "HTML"
created: "2026-05-26"
updated: "2026-11-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133995461191008520"]
fetched_at: "2026-12-23T12:48:39.321376+00:00"
---

# autowiki

## 出来ること

- エージェントがMarkdownの知識ページを作成・更新する際に、初期構成、索引、リンク、検索、構造チェックを管理する。ソースの取り込み、ページ間の関係探索、更新期限の確認もCLIから行える。

## 目的・背景

- READMEでは、LLMを使った開発中のプロジェクトについて、会話ログに埋もれがちな情報を相互リンク付きのWikiとして維持する用途を挙げている。

## 依存関係

- ローカル開発の導入にはGitとuvを使用する。セマンティック検索には任意のembeddings追加依存が必要。追加しない場合はキーワード検索を使用する。

## 実行条件

- プロジェクトのディレクトリから実行できる。Wikiの場所は現在のディレクトリから探索され、明示する場合は --wiki <path> を使用する。Claude向けと汎用の初期化を選択できる。OSの対応範囲は添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/mxmzb/autowiki.git` で取得し、`cd autowiki`、`uv tool install --editable .` を実行する。
2. 対象プロジェクトで `autowiki init . --target generic` を実行する。Claude向けは `--target claude` を使用する。
3. `autowiki add-source notes.md` で資料を追加する。
4. `autowiki index`、`autowiki lint`、`autowiki status` で索引と構造を確認する。

## 変更履歴

- 2026-12-23: 初回登録
