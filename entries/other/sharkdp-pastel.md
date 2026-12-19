---
name: "Pastel"
genre: "other"
url: "https://github.com/sharkdp/pastel"
repo: "sharkdp/pastel"
license: "Apache-2.0"
stars: 6669
language: "Rust"
created: "2019-06-02"
updated: "2026-05-01"
forks: 229
open_issues: 46
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9655
archived: false
flags: []
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134017607212917133"]
fetched_at: "2026-12-19T02:29:15.055180+00:00"
---

# Pastel

## 出来ること

- 色の生成、分析、変換、操作を行うコマンドラインツール。READMEには、`pastel distinct 8`で視覚的に区別しやすい色を生成する例や、色を別形式に変換する例が掲載されています。

## 目的・背景

- READMEでは、RGB、HSL、CIELAB、CIELCh、ANSI 8-bitおよび24-bitなど、複数の色形式・色空間を扱うツールとして説明されています。

## 依存関係

- ソースからインストールする場合はRust 1.83以上とCargoが必要とREADMEに記載されています。パッケージ経由の導入では、各パッケージ管理ツールを使う手順が掲載されています。

## 実行条件

- 端末で`pastel`コマンドを実行します。色は引数または標準入力から渡せます。READMEにはDebian系、Arch Linux、Nix、macOS、Windows、NetBSDなどの導入手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargoを使う場合、Rust 1.83以上の環境で`cargo install pastel`を実行します。例として、`pastel random | pastel mix red | pastel lighten 0.2 | pastel format hex`のようにコマンドをパイプでつなげられます。

## 変更履歴

- 2026-12-19: 初回登録
