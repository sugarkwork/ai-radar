---
name: "OpenHarness"
genre: "coding-agent"
url: "https://github.com/autonomous-ai/openharness"
repo: "autonomous-ai/openharness"
stars: 1530
forks: 148
open_issues: 106
size_kb: 903960
language: "TypeScript"
created: "2026-08-04"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119748377990828395"]
fetched_at: "2026-11-24T16:11:40.513522+00:00"
---

# OpenHarness

> 出典の確認日時: 2026-11-24 16:11 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code、Codex、Cursorなど複数のエージェントを並行して扱い、複数マシンのセッションを一つの画面にまとめるデスクトップアプリとCLIを提供する。READMEによると、各エージェントはtmux上で動作し、ハーネスごとにworktreeを作成できる。マシン間通信はWebRTCの直接接続、Cloudflare TURN、暗号化データを転送するリレーを使う構成として説明されている。

## 目的・背景

- READMEは、コーディングエージェントの作業を一つの画面で扱うことに加え、CAD、回路、ロボット、ゲーム、音楽などの分野に広げる用途を掲げている。性能値や暗号化方式はREADME記載の説明であり、この精査では独立検証していない。

## 依存関係

- ソースからビルドする場合、READMEにはNode.js 20以上、tmux、Xcode、Flutter 3.47以上 / Dart 3.13以上が必要とある。

## 実行条件

- READMEによると、配布アプリはmacOSまたはLinux向け。マシン側のCLI導入手順はインストールスクリプト、`harness login`、`harness remote-password set`、`harness start`の順。リモートマシンを接続するにはアプリのMachines → Link Machineを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI導入手順は、`curl -fsSL https://harness.autonomous.ai/cli/install.sh | bash`を実行し、続けて`harness login`、`harness remote-password set`、`harness start`を実行する。アプリからMachines → Link Machineを選ぶ。これは配布元の案内であり、この精査では実行していない。

## 変更履歴

- 2026-12-05: 初回登録
