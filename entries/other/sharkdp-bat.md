---
name: "bat"
genre: "other"
url: "https://github.com/sharkdp/bat"
repo: "sharkdp/bat"
license: "Apache-2.0"
stars: 61854
language: "Rust"
created: "2018-04-21"
updated: "2026-12-23"
forks: 2014
open_issues: 655
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 37334
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135740963561799842"]
fetched_at: "2026-12-24T05:29:05.925383+00:00"
---

# bat

## 出来ること

- 構文ハイライトとGit連携に対応するcat互換のターミナルツールです。ファイルや標準入力の表示、非表示文字の表示、ページャーによる出力、fzfのプレビュー表示などに使えます。READMEには、`bat README.md`、`bat -A /etc/hosts`、`fzf --preview "bat --color=always --number --line-range=:500 {}"`などの例があります。

## 目的・背景

- READMEでは、catの代替として、構文ハイライトやGit連携を備えたファイル表示ツールとして説明されています。

## 依存関係

- READMEに必須依存関係の一覧はありません。ページャーの例としてless、連携例としてfzfやgitなどが挙げられています。

## 実行条件

- READMEにはUbuntu/Debianでのaptによる導入例があり、Ubuntu 20.04以降、Debian 11以降でパッケージを利用できると記載されています。古い一部の環境では実行ファイル名が`batcat`になる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、単一ファイルは`bat README.md`、複数ファイルは`bat src/*.rs`で表示します。ページャーを使わずcatのように動かす場合は`--paging=never`を指定できます。

## 変更履歴

- 2026-12-24: 初回登録
