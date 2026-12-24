---
name: "eza"
genre: "other"
url: "https://github.com/eza-community/eza"
repo: "eza-community/eza"
license: "EUPL-1.2"
stars: 24417
language: "Rust"
created: "2023-07-28"
updated: "2026-08-06"
forks: 615
open_issues: 522
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8369
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135740963561799842"]
fetched_at: "2026-12-24T05:28:46.548800+00:00"
---

# eza

## 出来ること

- Unix/Linux に標準搭載される `ls` の代替として、ファイルやディレクトリを一覧表示する。ファイル種別やメタデータの色分け、シンボリックリンク・拡張属性・Git 情報の表示に対応する。ツリー表示、再帰表示、隠しファイル表示、ファイル種別や glob による絞り込み、項目の並べ替えなどをコマンドラインオプションで指定できる。

## 目的・背景

- READMEでは、従来の `ls` より多くの機能と使いやすい初期設定を備える、モダンな代替ツールとして説明されている。

## 依存関係

- READMEは単一バイナリであると説明している。追加の依存関係は、提供されたREADME本文からは確認できない。

## 実行条件

- READMEによると Windows、macOS、Linux で利用できる。Nix が設定済みで flake に対応している場合は `nix run github:eza-community/eza` で試せる。配布版ごとのインストール手順は `INSTALL.md` を参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Nix と flake が利用可能な環境では `nix run github:eza-community/eza` を実行する。引数を渡す例は `nix run github:eza-community/eza -- -ol`。通常の一覧表示では `eza`、詳細表示では `eza -l`、ツリー表示では `eza --tree` を使える。

## 変更履歴

- 2026-12-24: 初回登録
