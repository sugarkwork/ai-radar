---
name: "Winc"
genre: "other"
url: "https://github.com/DEEIX-AI/Winc"
repo: "DEEIX-AI/Winc"
stars: 5943
forks: 523
open_issues: 42
size_kb: 24648
language: "Rust"
created: "2026-11-04"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135376566725308480"]
fetched_at: "2026-12-23T07:27:33.515602+00:00"
---

# Winc

## 出来ること

- RustとCPUIで構築されたデスクトップエディタ。複数カーソル、Vimモード、Git差分表示・ステージング、統合ターミナル、LSP、SSHリモート編集、プラグインに対応。作者はmacOSでコールドスタートから初回描画まで95ms、100MBファイルを開いた際のメモリ35MBと報告している。測定結果はハードウェアとシステム負荷に依存する。

## 目的・背景

- 大きなファイルを開いた際の軽い動作と応答性を重視した編集環境。性能値は作者による測定で、独立検証は行っていない。

## 依存関係

- UIにはCPUIを使用。整形にはrustfmt、Prettier、Black、Ruff、gofmtなどの外部ツールを使用できる。ソースビルドはRust 1.99.1。LinuxでのPDFプレビューにはpoppler-utilsが必要。

## 実行条件

- macOS 11以降（Apple silicon/Intel）、Linux（x86_64/ARM64、glibc 2.28以降、X11/Wayland）、Windows 10 1809以降（x86_64/ARM64）。READMEによると開発・テストは主にmacOSで実施。GPL-3.0-or-laterとREADMEに表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは `winget install DEEIX-AI.Winc`、macOSでは `brew install --cask winc`。インストール後、PATHが設定されていれば `winc .` で現在のフォルダを開く。ソースから実行する場合はリポジトリ内で `cargo run --release`。

## 変更履歴

- 2026-12-23: 初回登録
