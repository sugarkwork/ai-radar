---
name: "DevReaper"
genre: "other"
url: "https://github.com/shy3130/devreaper"
flags: ["unverified"]
risk_notes: "安全性や容量削減効果は作者の説明に基づき、独立実測は未確認。READMEはAGPL-3.0と商用ライセンスを表示しているが、商用ライセンスの具体的条件は添付範囲では不明。インストール例はリモートスクリプトを直接実行するため、実行前に内容を確認する必要がある。"
repo: "shy3130/devreaper"
stars: 14
forks: 2
open_issues: 1
size_kb: 7477
language: "Rust"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "AGPL-3.0"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yttySs/status/2135982872393850961"]
fetched_at: "2026-12-25T02:30:00.862562+00:00"
---

# DevReaper

## 出来ること

- 作者によると、開発環境の再利用確認、小さな成果物の検証・保存、大容量の一時ファイルの隔離を支援する。MCP、Skill、セッションフックでAIエージェントと連携でき、単独のTUIとローカルWeb UIも備える。

## 目的・背景

- AIエージェントによる長時間の開発や実験で増える一時ファイルを整理し、稼働中の環境や有用な実験結果を保護することを目的とする。作者はプロセス、開いているファイル、スケジュール済みタスクなどを移動直前に再確認すると説明している。

## 依存関係

- 配布バイナリの実行にはNode.jsやRustツールチェーンは不要とREADMEに記載。ソースからのビルドにはstable RustとCargoが必要。

## 実行条件

- macOS、Linux、Windows向けのRust製単一バイナリ。AI連携なしでもTUIとWeb UIを利用できる。Webコンソールは127.0.0.1で動作すると記載されている。エージェント連携設定後は新しいセッションを開始する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの対象OS向けインストール手順を確認して導入する。`devreaper setup --dry-run` で設定変更をプレビューし、連携する場合は `devreaper setup --target codex` などを実行する。単独利用では `devreaper` でTUI、`devreaper ui` でWeb UIを開く。

## 変更履歴

- 2026-12-25: 初回登録
