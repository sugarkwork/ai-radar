---
name: "tmux"
genre: "other"
url: "https://github.com/tmux/tmux"
repo: "tmux/tmux"
stars: 51160
forks: 3143
open_issues: 32
size_kb: 27606
language: "C"
created: "2015-06-03"
updated: "2026-12-31"
archived: false
license: "ISC"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/zodchiii/status/2138620015867777077"]
fetched_at: "2027-01-01T04:44:37.816744+00:00"
---

# tmux

## 出来ること

- 1画面から複数の端末を作成・操作できる。画面から切り離してバックグラウンドで実行を続け、後から再接続できる。

## 目的・背景

- 端末セッションをまとめて扱い、画面を離れた後も実行を継続するための端末マルチプレクサ。

## 依存関係

- libevent 2.x と ncurses が必要。ソースからビルドする場合は C コンパイラ、make、pkg-config、yacc または bison が必要。バージョン管理から取得してビルドする場合は autoconf と automake も必要。

## 実行条件

- READMEでは OpenBSD、FreeBSD、NetBSD、Linux、macOS、Solaris で動作すると記載。配布バイナリの提供状況はプラットフォームにより異なり、古い場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースtarballからビルドする場合は `./configure && make`、続けて `sudo make install`。バージョン管理から取得する手順は `git clone https://github.com/tmux/tmux.git`、`cd tmux`、`sh autogen.sh`、`./configure && make`。

## 変更履歴

- 2027-01-01: 初回登録
