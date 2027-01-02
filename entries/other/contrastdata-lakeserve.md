---
name: "Contrast Lakeserve"
genre: "other"
url: "https://github.com/contrastdata/lakeserve"
repo: "contrastdata/lakeserve"
license: "Apache-2.0"
stars: 177
language: "Rust"
created: "2026-12-03"
updated: "2027-01-01"
forks: 11
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22881
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RoundtableSpace/status/2130350444081795117"]
fetched_at: "2027-01-02T02:36:46.106700+00:00"
---

# Contrast Lakeserve

## 出来ること

- Apache Icebergテーブル向けSQLサーバー。ファイルをサーバーなしでクエリする、ローカルDBとして起動する、カタログとオブジェクトストレージの前段にコーディネーターとワーカーを配置する利用形態がREADMEに記載されています。Spark ConnectクライアントとHTTP経由のSQLに対応し、READMEはPySparkクライアントの利用例も掲載しています。

## 目的・背景

- IcebergテーブルをSQLで扱い、シェルからのファイルクエリ、ローカルDB、分散構成で利用するためのサーバーとして説明されています。

## 依存関係

- READMEはRust製と記載しています。ローカルDBへのPySpark接続例はpysparkを利用します。その他のビルド依存関係はREADME本文から特定できません。

## 実行条件

- README記載の最新ビルドのインストール対象はApple silicon搭載macOS、x86-64またはARM64のLinuxです。インストーラーはSHA-256を確認し、`~/.local/bin`に配置すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、macOS（Apple silicon）またはLinux（x86-64/ARM64）で `curl -fsSL https://lakeserve.contrastdb.com | sh` を実行します。ファイルを直接クエリする場合は `lakeserve local -q "SELECT ... FROM 'file.parquet'"`、ローカルDBを起動する場合は `lakeserve start` を実行します。

## 変更履歴

- 2027-01-02: 初回登録
