---
name: "Second Brain Kit"
genre: "rag"
url: "https://github.com/FlamingPanda101/second-brain-kit"
repo: "FlamingPanda101/second-brain-kit"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-19"
updated: "2026-10-26"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 29
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2119936676961136776"]
fetched_at: "2026-11-26T07:20:41.366937+00:00"
---

# Second Brain Kit

> 出典の確認日時: 2026-11-26 07:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code の過去セッション、Obsidian の保管庫、任意の Gmail をローカルの SQLite 知識ベースに取り込み、キーワード検索で過去の作業やノートを探す。回答時に元の情報源へリンクする設計。Obsidian のノートはMarkdownファイルとして保管し、AIの書き込み先を `90 Agent Output` に限定する構成も含む。

## 目的・背景

- READMEでは、Claude Code のセッション履歴が既定で30日後に削除されるため、過去の作業経緯や解決策を再利用しにくいという課題に対し、セッション履歴やノートを蓄積して検索する目的を説明している。キーワード検索を採用し、ベクトルデータベースを必須にしない設計としている。

## 依存関係

- README記載の必要環境は Python 3.10 以上、git、Obsidian、Claude Code。Gmail取り込みは任意。

## 実行条件

- READMEでは Windows、macOS、Linux で動作するとしている。ローカルで実行する構成。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを clone し、そのフォルダで Claude Code を開いて「set up my second brain」と依頼する。Claude Code が `SETUP.md` に従ってセットアップし、ログインや費用が必要な操作の前に確認する、とREADMEに記載されている。

## 変更履歴

- 2026-12-05: 初回登録
