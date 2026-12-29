---
name: "LibrePCB"
genre: "other"
url: "https://github.com/LibrePCB/LibrePCB"
flags: ["unverified"]
risk_notes: "元投稿はAIエージェントからRPC経由で操作するMCPサーバーの追加を述べているが、添付READMEにはその機能、利用条件、設定手順の記載がなく確認できない。READMEにはQt 6.2以上という要件とUbuntu 20.04向けのQt 5パッケージ例が併記されており、同環境での対応条件は不明。"
repo: "LibrePCB/LibrePCB"
stars: 3097
forks: 357
open_issues: 228
size_kb: 62349
language: "C++"
created: "2015-06-19"
updated: "2026-12-29"
archived: false
license: "GPL-3.0"
commits_30d: 27
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/hsianghui/status/2137847901963620358"]
fetched_at: "2026-12-29T15:06:16.743328+00:00"
---

# LibrePCB

## 出来ること

- プリント基板を設計するための無料EDAスイート。元投稿はMCPサーバーによるAIエージェントとの連携を報告しているが、添付READMEでは確認できない。

## 目的・背景

- Windows、Linux、macOSでプリント基板を開発するためのツール。公式READMEによるとGNU GPLv3で公開されている。

## 依存関係

- ソースからのコンパイルと実行には、C++20対応コンパイラ、Rust 1.95以上のGNUツールチェーン、Qt 6.2以上とimageformatsプラグイン、OpenSSL、CMake 3.22以上が必要。OpenCASCADEとGLUは任意。これはREADMEの開発版向け要件であり、配布済みバイナリの導入条件とは区別する。

## 実行条件

- READMEはWindows、Linux、macOSへの対応を記載している。masterブランチは不安定版で、ワークスペースやライブラリ、プロジェクトを壊す可能性があるため、READMEは実用時に公式リリースを使うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ダウンロードページ https://librepcb.org/download/ から安定版を入手し、ユーザーマニュアル https://librepcb.org/docs/ を参照して導入する。基板設計の流れは https://librepcb.org/docs/quickstart/ のチュートリアルで確認できる。

## 変更履歴

- 2026-12-29: 初回登録
