---
name: "Magpie"
genre: "mcp-server"
url: "https://github.com/akshaykrishh/magpie"
repo: "akshaykrishh/magpie"
license: "GPL-3.0"
stars: 2
language: "Rust"
created: "2026-07-30"
updated: "2026-12-01"
forks: 0
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 1645
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとLinuxの実機でデスクトップアプリを手動実行した確認はまだなく、macOSのリリースもコード署名待ちです。Linuxでの実機動作やmacOSの配布状況は未確認です。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2123764314700235229"]
fetched_at: "2026-12-25T23:01:08.434908+00:00"
---

# Magpie

## 出来ること

- クリップボード内容をショートカットで保存し、スクリーンショットをOCR処理して全文検索可能にする機能をREADMEに記載。保存内容から利用者が項目を選んで作業キュー「Now」に移せます。MCPサーバーはキューの参照・項目取得・完了や失敗の記録・項目追加・検索を提供し、CLIからの操作やエージェントCLIへのキュー引き渡しにも対応すると説明されています。これらはREADME記載の機能であり、ここでは独立した実機検証をしていません。

## 目的・背景

- AIを使った作業中に複数のアプリやタブへ散らばるメモ、リンク、プロンプト等を一か所に集め、利用者が選んだ項目をエージェントから扱えるようにする目的がREADMEに記載されています。

## 依存関係

- ソースからデスクトップアプリをビルドする手順ではRust stableとpnpmが必要とされています。macOSではXcode Command Line Toolsも必要です。CLIはCargo workspaceからビルドする手順が示されています。

## 実行条件

- READMEはmacOSとLinuxを対象として記載しています。Linux向けには署名済みAppImageとdebの配布を案内し、macOS向けリリースはコード署名待ちで未公開としています。README自身がLinux実機でデスクトップアプリを手動実行した人はいないと明記しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeには `claude mcp add magpie -- /path/to/magpie serve-mcp` でMCPサーバーを登録する例がREADMEにあります。Linuxでは最新リリースからAppImageまたはdebを取得する手順、macOSではリポジトリをcloneし、`apps/desktop`で `pnpm install` と `pnpm tauri dev` を実行する手順が記載されています。

## 変更履歴

- 2026-12-25: 初回登録
