---
name: "TernFS"
genre: "finance-quant"
url: "https://github.com/XTXMarkets/ternfs"
repo: "XTXMarkets/ternfs"
license: "unknown"
stars: 1390
language: "Go"
created: "2025-09-02"
updated: "2026-12-24"
forks: 107
open_issues: 33
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 18737
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく概要であり、実環境での性能・可用性・耐障害性は独立に確認していない。ライセンスは取得済みメタデータで不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137029951027290573"]
fetched_at: "2026-12-27T10:54:50.460709+00:00"
---

# TernFS

## 出来ること

- 大容量の不変ファイルの読み書きを想定した分散ファイルシステム。READMEには、メタデータ管理、ブロック保存、クライアント、GC・スクラバー・マイグレーターなどの構成と、Goクライアントライブラリが記載されている。

## 目的・背景

- XTX Marketsの機械学習用途を想定し、単一データセンター規模で最大10 EBの論理ストレージ、1兆ファイル、100万クライアントなどを目標として挙げている。これらは設計目標であり、実測結果ではない。READMEは本プロジェクトを0.x系の開発中ソフトウェアと説明している。

## 依存関係

- README本文で確認できる構成要素には、RocksDB、LogsDB、Linux kernel module、FUSE、BPF、Dockerビルド環境がある。完全な依存一覧は提示されたREADME抜粋からは確認できない。

## 実行条件

- README記載のビルド例は `./build.sh alpine`。Alpine Linuxコンテナ内でビルドし、カーネルモジュール以外の成果物を `build/alpine` に出力する。Ubuntuコンテナを使う `./build.sh ubuntu` と、ホスト上で依存関係の導入が必要な `./build.sh release` も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリ内で `./build.sh alpine` を実行する。READMEでは、これによりカーネルモジュール以外の成果物をAlpine Linuxコンテナ内でビルドすると説明している。

## 変更履歴

- 2026-12-27: 初回登録
