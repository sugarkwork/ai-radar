---
name: "xtool"
genre: "other"
url: "https://github.com/xtool-org/xtool"
repo: "xtool-org/xtool"
license: "MIT"
stars: 19819
language: "Swift"
created: "2024-11-17"
updated: "2026-12-26"
forks: 1434
open_issues: 169
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 61
size_kb: 11705
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2132316145440924159"]
fetched_at: "2026-12-26T19:29:04.041538+00:00"
---

# xtool

## 出来ること

- SwiftPMパッケージからiOSアプリをビルドし、署名してインストールできる。Apple Developer Servicesとのプログラム連携にも対応。CLIにはセットアップ、認証、Darwin Swift SDK管理、プロジェクト作成・実行、デバイス一覧・アプリのインストール等のコマンドがある。READMEでは2.0ベータの機能としてホットリロード、Xcodeプロジェクトのビルド、macOSアプリのコンパイルを案内している。

## 目的・背景

- READMEはxtoolを、オープン標準を使ってXcode機能を再現するクロスプラットフォームツールと説明している。

## 依存関係

- READMEにはCLI利用の依存関係の詳細な一覧はない。XKitまたはXToolSupportはSwift Packageとして利用でき、SwiftPM依存関係に追加する例が掲載されている。

## 実行条件

- READMEに記載された対応環境はLinux、WSL、macOS。Linux/Windows向けとmacOS向けのインストールガイド、および初回アプリ作成チュートリアルが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、利用環境に対応するインストールガイドを参照し、xtoolをインストールする。続いて初回アプリのチュートリアルを進める。CLIの主要な流れは `xtool setup` でセットアップし、`xtool new` でSwiftPMプロジェクトを作成、`xtool dev` でビルド・実行する。

## 変更履歴

- 2026-12-26: 初回登録
