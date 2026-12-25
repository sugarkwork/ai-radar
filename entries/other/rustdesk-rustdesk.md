---
name: "RustDesk"
genre: "other"
url: "https://github.com/rustdesk/rustdesk"
repo: "rustdesk/rustdesk"
license: "AGPL-3.0"
stars: 137536
language: "Rust"
created: "2020-09-28"
updated: "2026-12-25"
forks: 22751
open_issues: 287
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 93937
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2136352492472693128"]
fetched_at: "2026-12-25T14:48:38.843322+00:00"
---

# RustDesk

## 出来ること

- RustDeskはRust製のリモートデスクトップソフトウェア。公式READMEでは、公開の rendezvous/relay サーバーを使う方法、自分でサーバーを設定する方法、独自サーバーを書く方法を案内している。投稿者は、離れた場所から家族のPCを支援する用途を紹介している。

## 目的・背景

- 家族のPCを遠隔で支援するための候補として投稿で紹介された。公式READMEは、データを自分で管理できることをソフトウェアの特徴として述べている。

## 依存関係

- 公式READMEのビルド手順ではRust開発環境、C++ビルド環境、vcpkg、およびlibvpx、libyuv、opus、aomを挙げている。デスクトップGUIはFlutterまたは非推奨のSciterを使用すると説明されている。

## 実行条件

- READMEにはWindows、Linux、macOS向けのSciter動的ライブラリの案内と、Linuxディストリビューション別のビルド依存パッケージ例がある。完成済みバイナリの配布先としてGitHub Releasesを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 遠隔支援に使う場合は、公式READMEの「BINARY DOWNLOAD」から配布先を確認する。README記載のソースビルド手順は、RustとC++の開発環境を用意し、vcpkgで依存ライブラリを導入して`cargo run`を実行する。

## 変更履歴

- 2026-12-25: 初回登録
