---
name: "binsider"
genre: "other"
url: "https://github.com/orhun/binsider"
repo: "orhun/binsider"
license: "Apache-2.0"
stars: 4551
language: "Rust"
created: "2023-08-14"
updated: "2026-12-20"
forks: 121
open_issues: 40
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19965
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135527314062749960"]
fetched_at: "2026-12-23T03:08:32.200937+00:00"
---

# binsider

## 出来ること

- 公式READMEによると、ELFバイナリの一般情報、セクション・セグメント・シンボル・リロケーションなどの静的解析、実行時のシステムコール・シグナル・実行フローの追跡、文字列抽出、hexdumpをターミナルUIで扱える。

## 目的・背景

- バイナリの静的・動的解析や文字列・リンクライブラリの確認を、一つのターミナルUIで行うツールとしてREADMEで紹介されている。

## 依存関係

- READMEに記載された導入方法はCargoを使う方法。追加の依存関係はREADMEの確認範囲では特定できない。

## 実行条件

- READMEの例では、インストール後に `binsider <binary>` を実行して対象バイナリを開く。READMEはELF解析を説明しているが、対応OSや詳細な実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- RustのCargo環境で `cargo install binsider` を実行し、続けて `binsider <binary>` で対象バイナリを指定する。

## 変更履歴

- 2026-12-23: 初回登録
