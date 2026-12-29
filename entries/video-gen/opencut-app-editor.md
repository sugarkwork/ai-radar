---
name: "OpenCut"
genre: "video-gen"
url: "https://github.com/OpenCut-app/editor"
flags: ["unverified"]
risk_notes: "書き直し版で現在利用できる具体的な編集機能と、対応するOSの詳細はREADMEからは確認できない。READMEに記載されたMCPサーバーやバッチレンダリングは今後の予定であり、現時点で利用できる機能としては確認できていない。"
repo: "OpenCut-app/editor"
stars: 101291
forks: 10178
open_issues: 391
size_kb: 28243
language: "TypeScript"
created: "2025-06-22"
updated: "2026-09-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/coolerwave/status/2124522715281347053"]
fetched_at: "2026-12-29T05:42:41.468315+00:00"
---

# OpenCut

## 出来ること

- OpenCutは、Web・デスクトップ・モバイル向けの無料オープンソース動画エディターとして紹介されている。対象リポジトリは全面的な書き直しの途中で、現在利用できる具体的な編集機能はREADMEからは確認できない。

## 目的・背景

- READMEによると、書き直し版では共通のRustコア、プラグイン、AIエージェント向けMCPサーバー、ヘッドレスモードなどを予定している。これらは予定であり、実装済みとは確認できない。作者は現在利用する版として別リポジトリのclassic版を案内している。

## 依存関係

- 開発にはprotoを使用する。READMEでは、リポジトリのルートで `proto use` を実行し、`.prototools` に固定されたツールを導入する手順を示している。

## 実行条件

- READMEにはLinux、macOS、WSLおよびWindows PowerShell向けのproto導入手順がある。開発用コマンドとしてWeb、API、デスクトップの起動例が記載されているが、各版の対応OSや完成度の詳細は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの案内に従ってprotoをインストールする。
2. リポジトリのルートで `proto use` を実行する。
3. Web開発環境は `moon run web:dev`、APIは `moon run api:dev` で起動する。READMEによると、それぞれlocalhostの5173番、8787番ポートを使用する。デスクトップ版は `moon run desktop:dev` を使い、詳細は同梱のデスクトップ向けREADMEを参照する。

## 変更履歴

- 2026-12-29: 初回登録
