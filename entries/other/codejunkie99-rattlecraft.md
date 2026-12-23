---
name: "RattleCraft"
genre: "other"
url: "https://github.com/codejunkie99/rattlecraft"
flags: ["unverified"]
risk_notes: "READMEによると実ペン・実プリンターでの検証は未実施。Windowsの直接印刷は非対応。一部機能は部分実装。READMEはApache-2.0と記載するが、取得済みGitHubメタデータのライセンスはunknown。 GitHub APIでライセンスを確認できていません。"
repo: "codejunkie99/rattlecraft"
stars: 99
forks: 11
open_issues: 0
size_kb: 30180
language: "Rust"
created: "2026-12-21"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Av1dlive/status/2135364404921380953"]
fetched_at: "2026-12-23T07:40:32.065855+00:00"
---

# RattleCraft

## 出来ること

- 作者のREADMEによると、レイヤー、マスク、調整レイヤー、PSD・PNGなどの読み書き、画像フィルター、タイムライン、3Dレイヤー、JSONパラメーターによる自動化に対応。CLIとMCPサーバーを提供する。

## 目的・背景

- 画像編集をデスクトップ、Web、CLI、AIエージェントから利用するためのRust製エディター。作者はPhotoCraftを機能設計の参考として挙げている。

## 依存関係

- CLI・MCP用にRust 1.97以降が必要。デスクトップ版はRuneを隣接ディレクトリに配置し、Rust 1.99.1を使用する手順が示されている。

## 実行条件

- READMEではmacOS・Windows・LinuxでCIテストを実施。Windowsの印刷はPDF保存を利用する。デスクトップのテストは画面なしで実行される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIをビルドする。
```bash
cargo build --release --locked --manifest-path rust-engine/Cargo.toml
rust-engine/target/release/rattlecraft-cli convert examples/sierra_dusk.psd out.png
```
全サブコマンドは `rattlecraft-cli --help` で確認できる。

## 変更履歴

- 2026-12-23: 初回登録
