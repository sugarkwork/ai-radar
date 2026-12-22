---
name: "CyberHand"
genre: "agent-framework"
url: "https://github.com/MoYeRanqianzhi/CyberHand"
repo: "MoYeRanqianzhi/CyberHand"
stars: 15
forks: 2
open_issues: 0
size_kb: 2564
language: "Rust"
created: "2026-12-17"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134811327877218543"]
fetched_at: "2026-12-21T07:31:46.110182+00:00"
---

# CyberHand

## 出来ること

- 画面の取得、キーボード・マウス操作、アクセシビリティ経由の操作をCLIやRustライブラリから利用できる。モデルを接続するとタスク委任や内蔵Agentを利用できると作者は説明している。

## 目的・背景

- AI Agentにデスクトップ操作機能を提供する。作者は長接続の再利用によるスクリーンショット取得時間の短縮を報告している。実用性と再現性は未確認。

## 依存関係

- READMEによると、直接操作にはモデルが不要。配布済みプログラムは追加のデスクトップ自動化ツール、FFmpeg、外部コーデックを必要としない。Cargoからのインストールにはネイティブビルドツールが必要。

## 実行条件

- 配布手順はWindows x64とLinux x86-64（glibc）向け。Linux配布版はUbuntu 22.04でビルドされている。READMEはソースビルドにRust 1.95以上を指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows向けCLI導入例。公式Releasesからinstall.ps1を取得し、内容を確認してから `.\install.ps1 cli -Version v0.1.0-alpha.2` を実行する。インストール先をPATHに追加し、`ch --version` で確認する。`cyberhand use screenshot` でモデルを使わず画面を取得する。

## 変更履歴

- 2026-12-22: 初回登録
